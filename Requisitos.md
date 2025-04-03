# Requisitos generales

- ### Gestión de Tipos de Vehículos
    - Identificador
    - Descripción
    - Estado

- ### Gestión de Marcas
    - Identificador
    - Descripción
    - Estado

- ### Gestión de Modelos
    - Identificador
    - Identificador de Marca
    - Descripción
    - Estado

- ### Gestión de Tipos de Combustible
    - Identificador
    - Descripción
    - Estado

- ### Gestión de Vehículos
    - Identificador
    - Descripción
    - No. Chasis
    - No. Motor
    - No. Placa
    - Tipo Vehiculo
    - Marca
    - Modelo
    - Tipo Combustible 
    - Estado

- ### Gestión de Clientes
    - Identificador
    - Nombre
    - Cedula
    - No. Tarjeta CR
    - Límite de Credito
    - Tipo Persona (Física / Jurídica) 
    - Estado

- ### Gestión de Empleados (quienes asisten al cliente en la renta)
    - Identificador
    - Nombre
    - Cédula
    - Tanda labor
    - Porciento Comision
    - Fecha Ingreso 
    - Estado

- ### Proceso de Inspección (previo a renta)
    - Identificador Transacción
    - Vehículo
    - Identificador Cliente
    - Tiene Ralladuras
    - Cantidad Combustible (1/4, ½, ¾, lleno) 
    - Tiene Goma respuesta
    - Tiene Gato
    - Tiene roturas cristal
    - Estado gomas (un check para cada una)
    - Fecha
    - Empleado inspección 
    - Estado 

- ### Proceso de Renta y Devolución de vehículos
    - No. Renta
    - Empleado
    - Vehículo
    - Cliente
    - Fecha Renta
    - Fecha Devolución
    - Monto x Día
    - Cantidad de días
    - Comentario
    - Estado
