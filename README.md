# 🔐 Práctica MFA — Unidad 5

Sistema de autenticación multifactor (MFA) con TOTP y Google Authenticator.

## 📁 Estructura del proyecto

```
mfa-practica/
├── server.js          ← Backend Node.js
├── package.json
└── public/
    └── index.html     ← Frontend
```

## 🚀 Pasos para ejecutar

### 1. Instalar dependencias (solo la primera vez)
```bash
npm install
```

### 2. Iniciar el servidor
```bash
node server.js
```

Verás: `✅ Servidor MFA corriendo en http://localhost:4000`

### 3. Abrir el frontend
Abre en tu navegador:
```
http://localhost:4000
```

## 🧪 Flujo de prueba

1. Haz clic en **"Generar Código QR"**
2. Escanea el QR con **Google Authenticator** (botón +)
3. El app te mostrará un código de 6 dígitos que cambia cada 30s
4. Ingresa ese código en el campo y pulsa **"Verificar"**
5. El sistema te dirá si es ✅ válido o ❌ inválido

## 📦 Dependencias

| Paquete | Uso |
|---------|-----|
| express | Servidor HTTP |
| speakeasy | Generar y validar TOTP |
| qrcode | Crear imagen QR |
| cors | Permitir peticiones cross-origin |
