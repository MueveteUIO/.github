# De una idea a producción

```mermaid
flowchart LR
  I[Issue] --> R[Rama tipo/n-nombre] --> P[Pull request] --> C{CI: Listo}
  C -->|squash| M[main] --> B[Imagen sha-1a2b3c4 firmada] --> D[dev]
  D --> V[Desplegar en prod] --> A{Aprobación} --> X[prod]
```

1. **Un issue, una rama, un pull request.** `error/12-tarifa-2027`,
   `mejora/20-modo-viaje`. El título del PR es el mensaje del commit:
   `feat(routing): …`, `fix(fares): …`.
2. **Orden entre repositorios**: `database` → `api` → `mobile` y `web`. Un cambio
   que los toca a todos son varios PR, y cada uno funciona con lo que ya está en
   `main` del anterior.
3. **CI.** Cada repositorio termina en un trabajo llamado `Listo`; es el único
   obligatorio, así que añadir o quitar pasos no cambia las reglas de la rama.
4. **`dev` es automático.** Al entrar en `main` se construye una vez, se firma y se
   despliega.
5. **`prod` es una decisión.** En *Actions → Desplegar en prod* se elige una versión
   que ya corrió en `dev`. Se comprueba antes de pedir aprobación y no se
   construye nada. Volver atrás es elegir la versión anterior.

## Entornos

| | `dev` | `prod` |
| --- | --- | --- |
| Quién lo dispara | cada cambio en `main` | una persona |
| Aprobación | no | sí |
| Secretos | propios del entorno | propios del entorno |

Secretos y variables, por entorno:

| Repositorio | Nombre | Para qué |
| --- | --- | --- |
| `api`, `web` | `DEPLOY_HOOK_URL` (secreto) | Webhook del proveedor. Sin él, solo se etiqueta la imagen. |
| `api`, `web` | `PUBLIC_URL` (variable) | Se comprueba después de desplegar. |
| `database` | `DATABASE_URL` (secreto) | Conexión con permiso para migrar. |
