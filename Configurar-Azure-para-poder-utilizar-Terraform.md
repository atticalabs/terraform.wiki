Para poder usar Terraform se debe crear una aplicación y obtener credenciales para poder ejecutar los comandos contra Azure.

**1) Active Directory**
1. Crear un AD en Azure
2. Ir a AppRegistration
3. Seleccionar NewRegistration

   1. Colocar un nombre
   2. Default Directory only - Single tenant
4. Ingresar al detalle del registro creado en el paso 2

   1. Generar un Client Secret
   1. Copiar y guardar el código generado

5. Guardar los siguientes valores que luego serán utilizados en los archivos de Terraform.

| Área | Valor |
| ------------- |:-------------:|
| Suscriptions  | SuscriptionID |
| AD/AppRegistration/{App} | Directory (tenant) ID |
| AD/AppRegistration/{App} | Application (client) ID |
| AD/AppRegistration/{App}/Certificates&Secrets | ClientSecret |

**2) Suscriptions**
1. Habilitar los permisos paral a aplicación

   1. Ir a la suscripción
   2. IAM
   3. Add Role Assignment

      1. Contributor
      2. Select: Buscar la app registrada en base a su nombre
      3. Guardar


