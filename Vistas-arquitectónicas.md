1. VISTA DE CONTEXTO (Context View)

Descripción general

El sistema es una plataforma monolítica diseñada para gestionar clientes, productos e información de ventas dentro de un entorno comercial.
Interactúa con actores externos y otros sistemas que dependen de la información generada por el proceso de facturación.

Actores externos

Cliente: Persona que realiza una compra o consulta su historial.

Vendedor: Usuario del sistema encargado de registrar ventas, actualizar inventarios y gestionar clientes.

Administrador: Usuario con permisos avanzados para configurar productos, gestionar roles y revisar reportes.

Sistema de Facturación / PDF: Servicio externo o módulo que recibe los datos de la venta para generar el comprobante en PDF.


                ┌──────────────────────┐
                │        Cliente       │
                └───────────┬──────────┘
                            │
                            │ Consulta historial, compras
                            ▼
                   ┌──────────────────────┐
                   │                      │
                   │   Sistema POS (App)  │
                   │    Arquitectura      │
                   │        Monolítica    │
                   └───────────┬──────────┘
        Registro ventas,       │            Admin gestiona roles
        gestión clientes        │
                                ▼
                ┌───────────────────────────┐
                │       Base de Datos       │
                └───────────────────────────┘

2. VISTA FUNCIONAL (Functional View)

Casos de uso principales

RF-01. Gestión de clientes

Registrar nuevo cliente

Actualizar cliente

Consultar cliente por ID

Listar clientes

RF-02. Gestión de productos

Registrar producto

Actualizar stock

Consultar producto por ID

Listar productos

RF-03. Gestión de ventas

Registrar venta

Asociar cliente + productos

Calcular montos y actualizar stock

Generar comprobante PDF

RF-06. Historial

Consultar ventas por cliente

Consultar ventas por producto

Consultar lista de ventas


                           
    ┌──────────────┐     ┌─────────────┐     ┌───────────────┐
    │   Vendedor    │     │   Sistema   │     │    Base de     │
    └──────┬───────┘     └──────┬──────┘     │     Datos       │
           │ Registrar cliente   │            └────────┬────────┘
           ├────────────────────>│ Guardar cliente     │
           │                     ├────────────────────>│ INSERT Cliente
           │                     │                     │
           │ Registrar venta     │                     │
           ├────────────────────>│ Verifica stock      │
           │                     ├────────────────────>│ SELECT Producto
           │                     │ Registra venta      │
           │                     ├────────────────────>│ INSERT Venta
           │                     │ Actualiza stock     │
           │                     ├────────────────────>│ UPDATE Producto
           │                     │ Genera PDF          │


3. VISTA DE INFORMACIÓN (Information / Data View)

Entidades principales

Cliente

id

nombre

contacto

historial (consulta)

createdAt, updatedAt

Producto

id

nombre

descripción

precio

stock

categoria

Venta

id

fecha

total

clienteId (FK)

Detalles de venta (productId, cantidad, subtotal)


      ┌──────────────┐       1        ┌──────────────┐
      │   Cliente     │───────────────>│    Venta     │
      └──────────────┘                └──────┬───────┘
                                             │ 1
                                             │
                                             │ N
                                   ┌─────────▼─────────┐
                                   │  DetalleVenta     │
                                   └─────────┬─────────┘
                                             │ N
                                             │
                                             │ 1
                                   ┌─────────▼─────────┐
                                   │     Producto       │
                                   └────────────────────┘


4. VISTA DE DESPLIEGUE (Deployment View)

Tu proyecto es monolítico, por lo que todo el código se ejecuta en un solo servidor.

Componentes físicos

Servidor local o nube (Node.js + Express)

Contiene todas las capas:

Routes

Controllers

Services

Repositories

Models

Base de datos SQLite

Almacena toda la información del negocio.

Thunder Client / Postman

Consume la API para pruebas.

Repositorio GitHub

Mantiene la documentación y la arquitectura.


───────────────────────────────

        SERVIDOR NODE.JS

───────────────────────────────

  - Express REST API
  - Capa de Rutas
  - Capa de Controladores
  - Capa de Servicios
  - Capa de Repositorios
  - Modelos Sequelize
  - Generación PDF

───────────────────────────────

              │
              │ Conexión SQLite
              ▼

───────────────────────────────

        BASE DE DATOS
            SQLite

───────────────────────────────

Herramientas externas:
- VS Code / GitHub
- Thunder Client
- Librería PDF



<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/063733d1-9178-4b1b-9496-d74e077c92c4" />
