# Proyecto Final – StyleHub 👗🛒

## 🤖 Introducción

Este repositorio implementa un sistema de comercio electrónico académico llamado StyleHub, cuyo propósito es permitir a los usuarios explorar un catálogo de productos, gestionar un carrito de compras, realizar pedidos y administrar su perfil. El backend está construido con Node.js, TypeScript y Prisma sobre SQLite, modelando entidades como usuarios, productos, categorías, carritos y órdenes. El frontend está desarrollado en Vue 3 con Pinia y Router, estructurado en componentes, vistas y stores que encapsulan la lógica de autenticación, gestión de productos y carrito. El proyecto responde a la necesidad de aplicar buenas prácticas de arquitectura fullstack, separación de capas (componentes, vistas, servicios, store), y documentación UML para representar la interacción entre frontend y backend en un entorno académico.

La solución está construida con:
- **Frontend**: Vue 3 + Vite + Pinia + Router
- **Backend**: Node.js + Express + TypeScript + Prisma (SQLite)
- **Arquitectura**: separación de capas (componentes, vistas, servicios, store), con documentación UML para reflejar la interacción entre frontend y backend.

---

## 📌 Flujo de la aplicación
1. **Usuario → App.vue**  
   - Renderiza `Navbar` y usa `Router` para decidir la vista.  
2. **Router → Vista**  
   - Carga dinámicamente `Home`, `Login`, `Cart`, etc.  
3. **Vista → Servicios/Controladores**  
   - Encapsulan lógica y validaciones (`AuthService`, `ProductService`, etc.).  
4. **Servicios → Store**  
   - Maneja estado global y acciones (`loginUser`, `addToCart`, `placeOrder`).  
5. **Store → Backend**  
   - Interactúa con entidades (`User`, `Product`, `Cart`, `Order`).  
6. **Backend → Store → Vista → Usuario**  
   - Respuesta reflejada en la UI.

---

## 📌 Caso de uso típico
- Un usuario se registra en **Register.vue**.  
- Inicia sesión en **Login.vue** → `AuthService` → `Store` → `User`.  
- Explora productos en **Home.vue** → `ProductService` → `Store` → `Product`.  
- Agrega un producto al carrito en **ProductDetail.vue** → `CartService` → `Store` → `CartItem`.  
- Finaliza la compra en **Cart.vue** → `CartService.checkout()` → `Store` → `Order`.  
- Consulta su historial en **Orders.vue** → `OrderService` → `Store` → `OrderItem`.

---

## 📌 Tecnologías usadas
- **Frontend**: Vue 3, Vite, Pinia, Vue Router, TypeScript  
- **Backend**: Node.js, Express, Prisma, SQLite  
- **Infraestructura**: Docker Compose (frontend, backend, DB)  
- **Documentación**: UML con PlantUML

---
