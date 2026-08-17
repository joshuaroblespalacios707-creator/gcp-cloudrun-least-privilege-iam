**🇲🇽 Español** | [🇬🇧 English](#-implementing-least-privilege-iam-policies-on-cloud-run)

# 🔐 Implementación de Políticas IAM de Mínimo Privilegio en Cloud Run

Documentación técnica de un laboratorio práctico de seguridad en GCP, enfocado en aplicar el **Principio de Menor Privilegio (PoLP)** en microservicios de Cloud Run mediante impersonación de cuentas de servicio y aislamiento fino de IAM.

---

## 📌 Resumen Ejecutivo

Este laboratorio tuvo como objetivo desplegar microservicios en **Google Cloud Run** garantizando el **Principio de Menor Privilegio** (*Principle of Least Privilege* — PoLP) mediante la gestión fina de políticas de **IAM**. Durante la práctica se identificaron vulnerabilidades derivadas del acceso público incondicional, la herencia inadvertida de permisos a nivel de proyecto, y se resolvieron restricciones organizacionales de seguridad.

| Detalle | Valor |
|---|---|
| Región | `us-central1` |
| Estado | Completado exitosamente |

---

## ⚠️ Desafíos Técnicos y Soluciones Implementadas

### Desafío 1 — Restricción de Políticas de Organización (Key Creation Disabled)

Al intentar crear la clave privada JSON para la cuenta de servicio (`gcloud iam service-accounts keys create key.json`), la plataforma rechazó la solicitud por la restricción organizacional `constraints/iam.disableServiceAccountKeyCreation`.

**Solución:** se migró la arquitectura de autenticación hacia **Impersonación de Cuentas de Servicio** (*Service Account Impersonation*), con tokens OIDC de identidad temporales generados en memoria mediante `--impersonate-service-account`.

---

### Desafío 2 — Herencia de Permisos de IAM a Nivel de Proyecto

Al asignar el rol `roles/run.invoker` a la Service Account a nivel de **proyecto**, esta obtuvo acceso automático a todos los servicios de Cloud Run presentes y futuros (como `billing-service-2`), violando el principio de menor privilegio.

**Solución:** se removió la vinculación de política a nivel de proyecto y se reasignó el rol `roles/run.invoker` de manera exclusiva a nivel del **recurso específico** `billing-service`.

---

## 📋 Secuencia Paso a Paso

1. **Despliegue del primer servicio privado:** se desplegó `billing-service` con la bandera `--no-allow-unauthenticated` para restringir el acceso público no autorizado.
2. **Creación de identidad dedicada:** se creó la cuenta de servicio personalizada `billing-initiator@project-64f8eebf-a8a7-4353-8db.iam.gserviceaccount.com`, para evitar el uso de la cuenta por defecto con rol Editor.
3. **Habilitación de impersonación:** se asignó el rol `roles/iam.serviceAccountTokenCreator` al usuario activo, para permitir la firma de tokens OIDC en tiempo de ejecución.
4. **Despliegue del segundo servicio (simulación de aislamiento):** se creó `billing-service-2` de forma privada. Se comprobó que, sin el aislamiento adecuado, la cuenta podía invocar ambos servicios debido a la herencia del proyecto.
5. **Aislamiento fino de IAM (Least Privilege):** se restringió el rol `roles/run.invoker` únicamente al recurso `billing-service`.
6. **Validación y auditoría de respuestas HTTP:**
   - Invocación a `billing-service`: **HTTP 200 OK** (procesado correctamente con el token de la Service Account).
   - Invocación a `billing-service-2`: **HTTP 403 Forbidden** (bloqueado exitosamente por falta de permisos en el recurso).

---

## 💻 Tabla de Comandos Ejecutados

| Propósito | Comando CLI |
|---|---|
| Crear Service Account | `gcloud iam service-accounts create billing-initiator --display-name="Billing Initiator"` |
| Autorizar impersonación | `gcloud iam service-accounts add-iam-policy-binding ${BILLING_INITIATOR_EMAIL} --member="user:${USER}" --role="roles/iam.serviceAccountTokenCreator"` |
| Vincular rol a recurso específico | `gcloud run services add-iam-policy-binding billing-service --region=us-central1 --member="serviceAccount:${BILLING_INITIATOR_EMAIL}" --role="roles/run.invoker"` |
| Invocación autorizada (Servicio 1) | `curl -X POST -H "Authorization: Bearer $(gcloud auth print-identity-token --impersonate-service-account=${BILLING_INITIATOR_EMAIL})" $BILLING_SERVICE_URL -d '{"userid":"1234"}'` |
| Prueba de denegación (Servicio 2) | `curl -X POST -H "Authorization: Bearer $(gcloud auth print-identity-token --impersonate-service-account=${BILLING_INITIATOR_EMAIL})" $BILLING_SERVICE_2_URL -d '{"userid":"1234"}'` |

---

## 📊 Resultado Final

| Recurso objetivo | Vinculación de política IAM | Método de autenticación | Resultado |
|---|---|---|---|
| `billing-service` | `roles/run.invoker` a nivel de recurso | Token OIDC impersonado | **200 Allowed** |
| `billing-service-2` | Ninguna (rol a nivel de proyecto removido) | Token OIDC impersonado | **403 Forbidden** |

---

## 🎓 Conclusión de Arquitectura

Se completó exitosamente la transición de una arquitectura expuesta e insegura hacia una arquitectura de microservicios con **defensa en profundidad**, control de acceso por identidad y principio de menor privilegio estricto.

---

## 📌 Notas

Este laboratorio forma parte de mi preparación continua hacia la certificación **Google Professional Cloud Security Engineer**, con enfoque práctico en IAM, impersonación de identidades y arquitecturas zero-trust en Cloud Run.

---
---

[⬆ Español version above](#-implementación-de-políticas-iam-de-mínimo-privilegio-en-cloud-run)

# 🔐 Implementing Least-Privilege IAM Policies on Cloud Run

Technical documentation of a hands-on GCP security lab focused on enforcing the **Principle of Least Privilege (PoLP)** on Cloud Run microservices, using service account impersonation and fine-grained IAM isolation.

---

## 📌 Executive Summary

The objective of this laboratory was to deploy microservices on **Google Cloud Run** enforcing the **Principle of Least Privilege (PoLP)** through fine-grained **Identity and Access Management (IAM)** policy bindings. Throughout the lab, potential security risks stemming from unauthenticated public access and project-level policy inheritance were analyzed and mitigated using modern cloud security best practices.

| Detail | Value |
|---|---|
| Region | `us-central1` |
| Status | Successfully completed |

---

## ⚠️ Technical Challenges & Architectural Solutions

### Challenge 1 — Organization Policy Constraint (Key Creation Disabled)

Attempting to create a service account JSON key file via `gcloud iam service-accounts keys create key.json` failed due to the organizational policy constraint `constraints/iam.disableServiceAccountKeyCreation`.

**Solution:** shifted the authentication workflow to **Service Account Impersonation**, utilizing short-lived runtime OIDC identity tokens generated dynamically via `--impersonate-service-account`.

---

### Challenge 2 — Project-Level IAM Policy Inheritance

Granting the `roles/run.invoker` role to the service account at the **project** level automatically granted invocation permissions to all current and future Cloud Run services (such as `billing-service-2`), violating PoLP.

**Solution:** removed project-wide policy bindings and bound the `roles/run.invoker` role exclusively at the **resource level** for `billing-service`.

---

## 📋 Step-by-Step Technical Execution

1. **Deploying first private service:** deployed `billing-service` with `--no-allow-unauthenticated` to block unauthenticated public ingress.
2. **Custom service account provisioning:** created dedicated service account `billing-initiator@project-64f8eebf-a8a7-4353-8db.iam.gserviceaccount.com`, avoiding the use of default Compute Engine credentials.
3. **Enabling impersonation credentials:** granted `roles/iam.serviceAccountTokenCreator` to the authenticated user account to allow OIDC token generation in memory.
4. **Deploying second service (isolation testing):** deployed `billing-service-2` in private mode to verify cross-service access controls.
5. **Resource-level IAM binding (Least Privilege):** configured `roles/run.invoker` strictly on `billing-service`.
6. **Verification & security audit:**
   - Invocation on `billing-service`: **HTTP 200 OK** (successfully authorized and executed).
   - Invocation on `billing-service-2`: **HTTP 403 Forbidden** (access denied as expected under least privilege).

---

## 💻 Key Commands Executed

| Purpose | CLI Command |
|---|---|
| Create service account | `gcloud iam service-accounts create billing-initiator --display-name="Billing Initiator"` |
| Authorize impersonation | `gcloud iam service-accounts add-iam-policy-binding ${BILLING_INITIATOR_EMAIL} --member="user:${USER}" --role="roles/iam.serviceAccountTokenCreator"` |
| Bind role to specific resource | `gcloud run services add-iam-policy-binding billing-service --region=us-central1 --member="serviceAccount:${BILLING_INITIATOR_EMAIL}" --role="roles/run.invoker"` |
| Authorized invocation (Service 1) | `curl -X POST -H "Authorization: Bearer $(gcloud auth print-identity-token --impersonate-service-account=${BILLING_INITIATOR_EMAIL})" $BILLING_SERVICE_URL -d '{"userid":"1234"}'` |
| Denial test (Service 2) | `curl -X POST -H "Authorization: Bearer $(gcloud auth print-identity-token --impersonate-service-account=${BILLING_INITIATOR_EMAIL})" $BILLING_SERVICE_2_URL -d '{"userid":"1234"}'` |

---

## 📊 Final Result

| Target resource | IAM policy binding | Authentication method | Result |
|---|---|---|---|
| `billing-service` | Resource-level `roles/run.invoker` | Impersonated OIDC token | **200 Allowed** |
| `billing-service-2` | None (project role removed) | Impersonated OIDC token | **403 Forbidden** |

---

## 🎓 Architecture Conclusion

Successfully transitioned from an exposed, insecure architecture to a **zero-trust, identity-aware microservice architecture**, adhering to strict least-privilege principles.

---

## 📌 Notes

This lab is part of my ongoing preparation for the **Google Professional Cloud Security Engineer** certification, with a hands-on focus on IAM, identity impersonation, and zero-trust architectures in Cloud Run.ervices.
