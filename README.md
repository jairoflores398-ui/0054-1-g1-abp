# Alky-Wallet 💰

Billetera digital web interactiva que permite a los usuarios gestionar sus finanzas de manera segura y sencilla. Aplicación educativa construida con HTML5, CSS3, JavaScript vanilla y Bootstrap 5.

## 📋 Tabla de Contenidos

- [Descripción](#descripción)
- [Características](#características)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Tecnologías](#tecnologías)
- [Credenciales de Prueba](#credenciales-de-prueba)
- [Funcionalidades Detalladas](#funcionalidades-detalladas)
- [Autor](#autor)

## 📝 Descripción

**Alky-Wallet** es una aplicación web de billetera digital que simula operaciones financieras básicas. Permite a los usuarios realizar depósitos, enviar dinero, consultar transacciones e iniciar sesión. La aplicación utiliza almacenamiento local del navegador para persistencia de datos.

## ✨ Características

- ✅ **Autenticación de usuario** - Login con validación de credenciales
- ✅ **Gestión de balance** - Visualización y actualización del saldo disponible
- ✅ **Depósitos** - Ingreso de dinero a la cuenta con confirmación
- ✅ **Transferencias** - Envío de dinero a otros usuarios
- ✅ **Historial de transacciones** - Registro completo de operaciones
- ✅ **Interfaz responsiva** - Compatible con dispositivos móviles y desktop
- ✅ **Diseño intuitivo** - Navegación clara y fácil de usar
- ✅ **Validación de datos** - Verificación de inputs antes de procesar operaciones

## 🔧 Requisitos

- Navegador web moderno (Chrome, Firefox, Safari, Edge)
- Conexión a Internet (para cargar Bootstrap y CDNs)
- JavaScript habilitado en el navegador

## 🚀 Instalación

### Opción 1: Clonar el repositorio

```bash
git clone <url-repositorio>
cd 0054-1-g1-abp
```

### Opción 2: Descargar archivo ZIP

1. Descargar el proyecto como ZIP
2. Extraer el contenido en una carpeta
3. Abrir `index.html` en el navegador

### Opción 3: Usar un servidor local

```bash
# Con Python 3
python -m http.server 8000

# Con Node.js (http-server)
npx http-server

# Con PHP
php -S localhost:8000
```

Luego acceder a: `http://localhost:8000`

## 💻 Uso

1. **Inicio**: Abre `index.html` en tu navegador
2. **Login**: Navega a "Login" e ingresa las credenciales de prueba
3. **Depósito**: Accede a "Deposito" e ingresa un monto
4. **Transferencia**: Ve a "Enviar Dinero" para transferir fondos
5. **Historial**: Consulta "Transacciones" para ver tu registro de operaciones

## 📁 Estructura del Proyecto

```
0054-1-g1-abp/
│
├── index.html                 # Página principal
├── login.html                 # Página de autenticación
├── deposit.html               # Página de depósitos
├── sendmoney.html             # Página de transferencias
├── transactions.html          # Página de historial de transacciones
│
├── assets/
│   ├── css/
│   │   └── style.css          # Estilos personalizados
│   ├── img/                   # Imágenes del proyecto
│   └── js/
│       ├── login.js           # Lógica de autenticación
│       ├── deposit.js         # Lógica de depósitos
│       ├── sendmoney.js       # Lógica de transferencias (primera parte)
│       ├── sendmoney2.js      # Lógica de transferencias (segunda parte)
│       ├── transactions.js    # Lógica de historial general
│       └── transactions.fragment.js  # Componente de fragmento de transacción
│
└── README.md                  # Este archivo
```

## 🛠️ Tecnologías

| Tecnología | Versión | Propósito |
|-----------|---------|----------|
| HTML5 | - | Estructura y semántica |
| CSS3 | - | Estilos y diseño responsivo |
| JavaScript | ES6+ | Lógica y interactividad |
| Bootstrap | 5.3.8 | Framework CSS para componentes |

### CDN Utilizados

- **Bootstrap CSS**: https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css
- **Bootstrap JS**: https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js

## 🔐 Credenciales de Prueba

Para acceder a la aplicación, usa las siguientes credenciales:

| Campo | Valor |
|-------|-------|
| Email | `usuario@gmail.com` |
| Contraseña | `123456` |

> **Nota**: Estas son credenciales simuladas únicamente para fines educativos.

## 🎯 Funcionalidades Detalladas

### 1. Autenticación (Login)
- Validación de email y contraseña
- Mensajes de confirmación/error
- Redirección automática tras login exitoso

**Archivo**: [assets/js/login.js](assets/js/login.js)

### 2. Depósitos
- Balance inicial de 100,000 unidades monetarias
- Confirmación de depósito antes de procesar
- Actualización del balance en tiempo real
- Formato de moneda con locales españoles

**Archivo**: [assets/js/deposit.js](assets/js/deposit.js)

### 3. Transferencias
- Envío de dinero a otros usuarios
- Validación de datos del destinatario
- Registro automático en historial
- Confirmación de operación

**Archivos**: 
- [assets/js/sendmoney.js](assets/js/sendmoney.js)
- [assets/js/sendmoney2.js](assets/js/sendmoney2.js)

### 4. Historial de Transacciones
- Visualización completa de operaciones realizadas
- Información detallada por transacción (fecha, tipo, monto, saldo)
- Filtrado y ordenamiento de datos

**Archivos**:
- [assets/js/transactions.js](assets/js/transactions.js)
- [assets/js/transactions.fragment.js](assets/js/transactions.fragment.js)

## 🎨 Diseño y Estilos

- **Clase `.sin-flechas`**: Elimina las flechas de los inputs numéricos en navegadores Chrome, Firefox y Safari
- **Diseño responsivo**: Se adapta a pantallas de todos los tamaños
- **Tema de colores**: Utiliza paleta estándar de Bootstrap

**Archivo**: [assets/css/style.css](assets/css/style.css)

## 🧪 Almacenamiento

La aplicación utiliza **localStorage** del navegador para:
- Persistencia de transacciones entre sesiones
- Almacenamiento de balance actualizado
- Registro de operaciones históricas

## 📱 Compatibilidad

- ✅ Chrome/Chromium (versión 90+)
- ✅ Firefox (versión 88+)
- ✅ Safari (versión 14+)
- ✅ Edge (versión 90+)
- ✅ Navegadores móviles modernos

## 🔄 Flujo de la Aplicación

```
┌─────────────┐
│   Index     │ ← Página de bienvenida
└─────┬───────┘
      │
      ├─→ Login → (Validación) → Dashboard
      ├─→ Deposit → (Ingreso de dinero) → Balance actualizado
      ├─→ SendMoney → (Transferencia) → Transacción registrada
      └─→ Transactions → (Historial) → Ver operaciones
```

## 🚨 Limitaciones y Consideraciones

- ❗ No incluye validación avanzada de seguridad
- ❗ Las credenciales están hardcodeadas (solo para educación)
- ❗ No hay conexión con backend real
- ❗ Los datos se pierden si se limpia el localStorage
- ❗ No implementa encriptación de datos

## 🔮 Mejoras Futuras

- [ ] Backend real con base de datos
- [ ] Autenticación segura con tokens JWT
- [ ] Validación de email verificado
- [ ] Recuperación de contraseña
- [ ] Notificaciones por email
- [ ] Exportación de estados de cuenta
- [ ] Múltiples idiomas
- [ ] Autenticación de dos factores (2FA)
- [ ] Dashboard con gráficos de gastos
- [ ] Integración con APIs de bancos reales

## 📝 Notas de Desarrollo

### Variables Globales
- `balanceInicial`: Balance inicial del usuario (100,000)
- `formLoginEl`, `formDepositoEl`: Elementos del formulario del DOM

### Funciones Principales

#### `validarCredenciales(email, password)`
Valida las credenciales del usuario contra base de datos simulada.

#### `confirm()` y `alert()`
Se utilizan para confirmaciones y notificaciones al usuario.

### Event Listeners
- `submit`: Para procesamiento de formularios
- `addEventListener`: Para capturar eventos de usuario

## 📞 Soporte

Para reportar bugs o sugerencias, contacta al desarrollador o abre un issue en el repositorio.

## 📄 Licencia

Este proyecto es de código abierto y puede ser utilizado libremente con fines educativos.

---

**Versión**: 1.0.0  
**Última actualización**: Junio 2024  
**Desarrollado para**: Educación en Desarrollo Web Frontend
