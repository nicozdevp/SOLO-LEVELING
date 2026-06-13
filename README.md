

## Descripción del proyecto

**Solo Leveling* es una aplicación web de comercio electrónico desarrollada con el framework **Django 5** como proyecto académico para la asignatura de Programación Web. La plataforma simula una tienda en línea orientada a la venta de productos de entretenimiento y videojuegos, implementando un flujo de compra completo desde la navegación del catálogo hasta el procesamiento del pago.

La aplicación contempla tres roles de usuario. Los **clientes** pueden explorar el catálogo, gestionar su carrito y realizar compras; aquellos con suscripción activa obtienen descuentos exclusivos acumulables sobre las ofertas vigentes. Los **administradores** tienen acceso al panel de gestión de productos, usuarios, bodega e historial de ventas. Los **superusuarios** comparten las mismas capacidades administrativas. Los **visitantes anónimos** pueden navegar el catálogo sin necesidad de registrarse.

El sistema de inventario opera a nivel de unidad individual a través del modelo `Bodega`, lo que permite rastrear cada artículo físico de forma independiente y asociarlo directamente a la línea de detalle de la boleta correspondiente al momento de concretar una venta. Las boletas generadas siguen un ciclo de estados (Vendido → Despachado → Entregado / Anulado) que el personal puede actualizar desde el panel de ventas.

Para el procesamiento de pagos se integró la pasarela **Transbank WebPay Plus** mediante su SDK oficial de Python, utilizando el entorno de integración (modo pruebas) durante el desarrollo. El pago puede iniciarse directamente desde la ficha de un producto mediante el botón "Comprar ahora", o bien desde el carrito de compras. Una vez confirmada la transacción, el sistema genera la boleta y su detalle de forma automática y vacía el carrito.

---

## Tecnologías utilizadas---

- **Backend:** Python 3 · Django 5.0.6 · Django REST Framework 3.15
- **Base de datos:** SQLite (desarrollo) · compatible con Oracle y SQL Server
- **Pagos:** Transbank WebPay Plus SDK 5.0
- **Correo electrónico:** Gmail SMTP (recuperación de contraseña)
- **Frontend:** Bootstrap 5 · DataTables · HTML5 · CSS3 · JavaScript
- **Imágenes:** Pillow

---

## Roles de usuario

| Rol | Acceso |
|---|---|
| **Visitante anónimo** | Catálogo, ficha de producto, registro |
| **Cliente** | Todo lo anterior + carrito, compras, mis datos, mis compras, cambio de contraseña |
| **Administrador** | Gestión de productos, usuarios, bodega, ventas y boletas |
| **Superusuario** | Mismas capacidades que Administrador |

---

## Funcionalidades principales

- Catálogo de productos con búsqueda por nombre y ficha de detalle
- Sistema de descuentos por oferta y por suscripción (acumulables)
- Registro y autenticación de usuarios con perfiles extendidos (RUT, dirección, imagen)
- Carrito de compras con cálculo automático de IVA (19%) y descuentos
- Integración de pago con Transbank WebPay Plus
- Generación automática de boletas con detalle por unidad de bodega
- Control de stock en tiempo real basado en inventario unitario (Bodega)
- Panel administrativo: CRUD de productos, usuarios y bodega
- Historial de ventas con cambio de estado de boletas
- Recuperación de contraseña por correo electrónico con contraseña provisional
- API REST con Django REST Framework (en desarrollo)

---

## Instalación y ejecución

```bash
# 1. Crear y activar entorno virtual
python -m venv .venv
source .venv/bin/activate        # Linux/Mac
.venv\Scripts\activate           # Windows

# 2. Instalar dependencias
pip install -r requirements.txt

# 3. Aplicar migraciones y ejecutar el servidor
python manage.py migrate
python manage.py runserver

# 4. Poblar la base de datos con datos de prueba (opcional)
# Ingresar a: http://localhost:8000/poblar



# SOLO-LEVELING
