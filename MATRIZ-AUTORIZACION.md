# Matriz de autorizacion 

## Repositorio

<https://github.com/oamr86/oscar-reactSecure.git>

## Boveda

Documento entregable de la Practica 2. Una fila por operacion. La columna
`authz.ts` apunta a la linea real de `src/lib/authz.ts` que implementa la regla:
si no podes apuntar a una linea concreta, esa regla esta regada por el codigo
en vez de vivir en la politica, y eso es un hallazgo que hay que anotar.

| Operacion | ANALISTA | APROBADOR | AUDITOR | Condicion ABAC | authz.ts |
|---|---|---|---|---|---|
| Ver solicitud | Si | Si| Si| | L17 |
| Crear solicitud |Si | Si | No | Misma sucursal | L26 |
| Resolver solicitud | No | Si | No | misma sucursal + estado PENDIENTE + no es quien la creo | L37 |
| Ver bitacora | | | | | L54 |

## Los agujeros que justifican cada linea

Una linea por agujero: que se rompe si esa regla no existe.

- Resolver / rol: Otros roles adicionales adicionales a Aprobador pueden resolver solicitudes 
- Resolver / sucursal: Un usuario que no pertenece a la sucursal podria aprobar.
- Resolver / estado: Solo se deben poder aprobar solicitudes pendientes, si esta no esta, se podrian aprobar solicitudes, ya aprobadas
- Resolver / doble control: Si no existe esta condicion un usuario podria crear y aprobar la misma solicitud
- Ver / sucursal: Un usuario podria ver solicitudes de otra sucursal
- Ver / excepcion del auditor: Un auditor no podria ver solicitudes si no pertenece a la sucursal donde la solicitud fue creada
- Crear / roles excluidos: Un auditor podria crear solicitudes

## Evidencia de ataques fallidos

Para cada ataque: que se intento, que respondio la app, y **que quedo en la base**
(el estado sin cambiar es lo que prueba la defensa, no el mensaje de error).

1. puedeVer(ana, deCentral): { permitido: true }
2. puedeVer(ana, deHeredia): {
  permitido: false,
  motivo: 'No tiene permiso para ver esta solicitud'
}
3. puedeVer(dina, deHeredia): { permitido: true }
4. puedeVer(edu, deCentral): {
  permitido: false,
  motivo: 'No tiene permiso para ver esta solicitud'
}