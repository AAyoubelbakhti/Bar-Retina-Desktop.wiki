


# Visión General del Proyecto
El proyecto consta de dos aplicaciones que se comunican mediante un servidor central para gestionar los pedidos en un bar:

- **Aplicación Android**: Permite a los camareros tomar pedidos desde dispositivos móviles y enviarlas al servidor.
- **Aplicación de Escritorio**: Recibe y gestiona los pedidos, proporcionando una vista detallada para el personal de cocina o barra.

## 1. Android
- **Repositorio**: [https://github.com/AAyoubelbakhti/Bar-Retina-App](https://github.com/AAyoubelbakhti/Bar-Retina-App)
- **Descripción**: La aplicación móvil para Android permite al usuario seleccionar una mesa, añadir productos al pedido y enviar la orden al servidor.

### Funciones Principales
- **Pantalla de Selección de Mesa**:  
  Permite al usuario elegir una mesa específica para iniciar un nuevo pedido.

- **Pantalla de Pedido**:  
  - Permite añadir notas y seleccionar productos.
  - Muestra una lista de productos añadidos con opciones de cantidad y edición.
  - Incluye un botón de confirmación para enviar el pedido.

- **Pantalla de Tags**:  
  Permite clasificar los productos en categorías (tags) para una selección rápida y eficaz.

### Flujo de Comunicación
La aplicación Android se conecta al servidor mediante una API REST, enviando los datos del pedido en un formato JSON para que el servidor los almacene y los transmita a la aplicación de escritorio.

---

## 2. Desktop
- **Repositorio**: [https://github.com/AAyoubelbakhti/Bar-Retina-Desktop](https://github.com/AAyoubelbakhti/Bar-Retina-Desktop)
- **Descripción**: La aplicación de escritorio se encarga de recibir y organizar los pedidos que llegan desde la aplicación Android. Proporciona una interfaz para revisar detalles de los pedidos y actualizar su estado.

### Funciones Principales
- **Pantalla de Lista de Pedidos**:  
  Muestra todos los pedidos activos, permitiendo filtrarlos por estado o mesa.

- **Pantalla de Detalle de Pedido**:  
  - Muestra detalles de cada pedido, incluyendo productos, mesa y estado.
  - Permite al personal cambiar el estado del pedido, como "en preparación" o "servida".

### Flujo de Comunicación
La aplicación de escritorio obtiene los datos desde el servidor mediante una API REST, permitiendo la actualización en tiempo real de los pedidos desde la aplicación Android.

---

## Comunicación entre Aplicaciones
Ambas aplicaciones se comunican mediante un servidor central que:
1. Recibe datos de pedido desde la aplicación Android y los almacena.
2. Proporciona datos actualizados a la aplicación de escritorio en tiempo real.

### Diagrama de Comunicación
```plaintext
[Aplicación Android] --> [Servidor] <-- [Aplicación de Escritorio]
```

## Wireframes de Funciones Principales
### Aplicación Android
- Selección de Mesa
- Pantalla de Pedido
- Pantalla de Tags

### Aplicación de Escritorio
- Lista de Pedidos
- Detalle de Pedido

### Aplicación Android

![wireframe android](https://i.pinimg.com/1200x/9e/98/83/9e9883a6ffccbda55914e039f690c0f8.jpg)

### Aplicación de Escritorio

![wireframe desktop](https://i.pinimg.com/1200x/02/41/8c/02418c2bb908b11ab97048f248ca10f7.jpg)
