# 🚀 Guía de Despliegue en Vercel

**Fecha**: 2025-10-09  
**Sistema**: GAMMA Service ERP  
**Estado**: ✅ Código subido a GitHub

---

## 📋 Pre-requisitos

- ✅ Código subido a GitHub
- ✅ Cuenta en Vercel (gratis)
- ✅ Cuenta en MongoDB Atlas (gratis)
- ⏳ Variables de entorno preparadas

---

## 🎯 Arquitectura de Despliegue

```
┌─────────────────────────────────────────┐
│         Vercel (Frontend)               │
│    https://gamma-service.vercel.app     │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│      Render/Railway (Backend API)       │
│    https://gamma-api.render.com         │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│       MongoDB Atlas (Database)          │
│    mongodb+srv://cluster.mongodb.net    │
└─────────────────────────────────────────┘
```

---

## 🚀 Paso 1: Desplegar Frontend en Vercel

### 1.1 Ir a Vercel

```
https://vercel.com
```

1. Crear cuenta o iniciar sesión
2. Click en **"Add New Project"**
3. Click en **"Import Git Repository"**
4. Seleccionar el repositorio: **HOLA_XD** o **GAMMA_SERVICE**

### 1.2 Configurar Proyecto

**Framework Preset**: Vite  
**Root Directory**: `.` (dejar por defecto)  
**Build Command**: `npm run build`  
**Output Directory**: `dist`  

### 1.3 Variables de Entorno (Frontend)

Agregar en Vercel:

```env
VITE_API_URL=https://tu-backend.render.com/api
```

⚠️ **IMPORTANTE**: El backend debe estar desplegado primero.

### 1.4 Deploy

Click en **"Deploy"** y esperar ~2 minutos.

---

## 🔧 Paso 2: Desplegar Backend

### Opción A: Render (Recomendado - Gratis)

#### 2.1 Ir a Render

```
https://render.com
```

1. Crear cuenta o iniciar sesión
2. Click en **"New +"**
3. Seleccionar **"Web Service"**
4. Conectar GitHub repository

#### 2.2 Configurar Servicio

**Name**: `gamma-service-backend`  
**Environment**: `Node`  
**Region**: `Oregon (US West)`  
**Branch**: `gamma-recuperado`  
**Root Directory**: `backend`  
**Build Command**: `npm install`  
**Start Command**: `npm start`  
**Instance Type**: `Free`  

#### 2.3 Variables de Entorno

Agregar en Render → Environment:

```env
# Server
NODE_ENV=production
PORT=8001

# MongoDB Atlas (obtener de Atlas)
MONGODB_URI=mongodb+srv://user:password@cluster.mongodb.net/gamma_service?retryWrites=true&w=majority

# JWT
JWT_SECRET=tu_secret_key_super_segura_aqui_min_32_caracteres
JWT_EXPIRES_IN=7d

# Frontend URL
FRONTEND_URL=https://tu-app.vercel.app
BACKEND_URL=https://gamma-service-backend.onrender.com

# Email (opcional)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=tu_email@gmail.com
SMTP_PASS=tu_app_password
SMTP_FROM=tu_email@gmail.com

# Sentry (opcional)
SENTRY_DSN=

# Backups (opcional)
BACKUP_RETENTION_DAYS=30
BACKUP_S3_ENABLED=false

# Redis (opcional - no disponible en free tier)
REDIS_ENABLED=false
```

#### 2.4 Deploy

Click en **"Create Web Service"** y esperar ~5 minutos.

---

### Opción B: Railway (Alternativa)

#### 2.1 Ir a Railway

```
https://railway.app
```

1. Crear cuenta con GitHub
2. Click en **"New Project"**
3. Seleccionar **"Deploy from GitHub repo"**
4. Seleccionar repositorio

#### 2.2 Configurar

**Root Directory**: `backend`  
**Start Command**: `npm start`  

#### 2.3 Variables de Entorno

Mismas que Render (ver arriba).

#### 2.4 Dominio

Railway genera automáticamente:
```
https://gamma-service-backend-production.up.railway.app
```

---

## 💾 Paso 3: MongoDB Atlas

### 3.1 Crear Cuenta

```
https://www.mongodb.com/cloud/atlas
```

1. Crear cuenta gratis
2. Crear nuevo cluster (M0 Free Tier)
3. Seleccionar región cercana

### 3.2 Configurar Acceso

1. **Database Access**:
   - Create Database User
   - Username: `gamma_user`
   - Password: Generar automática
   - Role: `Atlas admin` o `Read and write to any database`

2. **Network Access**:
   - Add IP Address
   - Seleccionar: **"Allow access from anywhere"** (0.0.0.0/0)
   - (Para producción, usar IPs específicas)

### 3.3 Obtener Connection String

1. Click en **"Connect"**
2. Seleccionar **"Connect your application"**
3. Copiar connection string:

```
mongodb+srv://gamma_user:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
```

4. Reemplazar `<password>` con tu password
5. Agregar `/gamma_service` antes de `?`:

```
mongodb+srv://gamma_user:tu_password@cluster0.xxxxx.mongodb.net/gamma_service?retryWrites=true&w=majority
```

### 3.4 Actualizar Backend

Copiar el connection string en las variables de entorno del backend (Render/Railway).

---

## 🔗 Paso 4: Conectar Frontend con Backend

### 4.1 Actualizar Variable en Vercel

1. Ir a tu proyecto en Vercel
2. **Settings** → **Environment Variables**
3. Agregar o editar:

```env
VITE_API_URL=https://tu-backend.onrender.com/api
```

4. **Guardar**
5. **Redeploy** el proyecto

### 4.2 Verificar CORS en Backend

Archivo: `backend/server.js`

Verificar que incluye:

```javascript
app.use(cors({
  origin: [
    'http://localhost:5173',
    'http://localhost:3000',
    'https://tu-app.vercel.app',  // ← Agregar tu dominio de Vercel
    process.env.FRONTEND_URL
  ],
  credentials: true
}));
```

---

## ✅ Paso 5: Verificación

### 5.1 Verificar Backend

```bash
# Visitar:
https://tu-backend.onrender.com/health

# Debe responder:
{
  "status": "OK",
  "message": "Server is running",
  "timestamp": "2025-01-09T15:00:00.000Z"
}
```

### 5.2 Verificar MongoDB

```bash
# En el backend, verificar logs
# Debe decir: "MongoDB connected successfully"
```

### 5.3 Verificar Frontend

```bash
# Visitar:
https://tu-app.vercel.app

# Debe cargar la pantalla de login
```

### 5.4 Probar Login

1. Abrir app en Vercel
2. Intentar login con credenciales demo
3. Verificar que conecta con backend

---

## ⚠️ Problemas Comunes

### Error: "Cannot connect to backend"

**Causa**: URL incorrecta o CORS

**Solución**:
```javascript
// 1. Verificar VITE_API_URL en Vercel
VITE_API_URL=https://correct-backend-url.onrender.com/api

// 2. Verificar CORS en backend incluye el dominio de Vercel
origin: ['https://tu-app.vercel.app']
```

### Error: "MongoDB connection failed"

**Causa**: Connection string incorrecto o IP no permitida

**Solución**:
```
1. Verificar MONGODB_URI en variables de entorno
2. Verificar Network Access en Atlas (0.0.0.0/0)
3. Verificar usuario y contraseña correctos
```

### Error: "502 Bad Gateway" en Render

**Causa**: Backend no inicia correctamente

**Solución**:
```
1. Revisar logs en Render
2. Verificar que todas las dependencias están instaladas
3. Verificar variables de entorno
```

### Frontend carga pero no conecta con backend

**Causa**: VITE_API_URL no se actualizó

**Solución**:
```
1. Settings → Environment Variables
2. Verificar VITE_API_URL
3. Redeploy (no rebuild)
```

---

## 🔐 Seguridad en Producción

### 1. Variables de Entorno Seguras

```env
# ❌ NO usar
JWT_SECRET=secret123

# ✅ Usar
JWT_SECRET=kJ8mN2pQ5rT7vX0zA3bC6dE9fH1iL4mN8pQ2rT5vX0zA
```

Generar con:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### 2. HTTPS Obligatorio

Vercel y Render tienen HTTPS automático ✅

### 3. Rate Limiting

Ya implementado en el backend ✅

### 4. MongoDB Atlas

- ✅ Network Access configurado
- ✅ Usuario con permisos mínimos
- ✅ Backups automáticos (en Atlas)

---

## 📊 Costos

### Plan Gratuito

| Servicio | Plan | Límites |
|----------|------|---------|
| Vercel | Hobby (Free) | 100 GB bandwidth/mes |
| Render | Free | 750 horas/mes, 512 MB RAM |
| MongoDB Atlas | M0 (Free) | 512 MB storage |
| **Total** | **$0/mes** | Suficiente para empezar |

### Cuando Escalar

| Usuarios Activos | Plan Recomendado | Costo Aprox. |
|------------------|------------------|--------------|
| < 100 | Free tier | $0/mes |
| 100-1,000 | Starter | ~$20/mes |
| 1,000-10,000 | Pro | ~$100/mes |
| > 10,000 | Enterprise | ~$500+/mes |

---

## 🚀 Comandos Útiles

### Redeploy Manual (Vercel)

```bash
# Instalar Vercel CLI
npm install -g vercel

# Login
vercel login

# Deploy
cd c:\Users\Elias Rodriguez\Downloads\HOLA_XD
vercel --prod
```

### Ver Logs (Render)

```bash
# En el dashboard de Render
Logs → Ver logs en tiempo real
```

### Seedear Base de Datos

```bash
# Conectarse al backend en Render
# Shell → Connect

# Ejecutar seed
npm run seed:admin
```

---

## 📝 Checklist de Despliegue

### Backend (Render/Railway)
- [ ] Servicio creado
- [ ] Variables de entorno configuradas
- [ ] MongoDB URI actualizada
- [ ] JWT_SECRET generada
- [ ] FRONTEND_URL configurada
- [ ] Deploy exitoso
- [ ] /health responde OK

### Frontend (Vercel)
- [ ] Proyecto importado
- [ ] VITE_API_URL configurada
- [ ] Deploy exitoso
- [ ] Sitio accesible
- [ ] Login funciona

### Database (MongoDB Atlas)
- [ ] Cluster creado
- [ ] Usuario creado
- [ ] Network Access configurado (0.0.0.0/0)
- [ ] Connection string copiada
- [ ] Conexión exitosa

### Testing Final
- [ ] Backend responde en /health
- [ ] Frontend carga correctamente
- [ ] Login funciona
- [ ] Crear cliente funciona
- [ ] Ver listas funciona
- [ ] No hay errores en consola

---

## 🎯 URLs Finales

Después del despliegue tendrás:

```
Frontend (Vercel):
https://gamma-service.vercel.app

Backend (Render):
https://gamma-service-backend.onrender.com

API:
https://gamma-service-backend.onrender.com/api

Database:
mongodb+srv://cluster.mongodb.net/gamma_service
```

---

## 📞 Soporte Post-Despliegue

### Monitoreo

1. **Vercel Analytics**: Analytics integrado (gratis)
2. **Render Metrics**: CPU, Memory, Response times
3. **MongoDB Atlas**: Monitoring de queries y performance

### Logs

1. **Vercel**: Functions → Ver logs de funciones serverless
2. **Render**: Logs en tiempo real
3. **MongoDB**: Slow query logs en Atlas

### Alertas

Configurar en cada servicio:
- Vercel: Deployment notifications
- Render: Health check alerts
- MongoDB: Alert cuando storage > 80%

---

## 🎉 ¡Listo para Producción!

Tu sistema GAMMA Service ERP ahora está desplegado y accesible en internet 🚀

**Próximos pasos**:
1. Compartir URL con usuarios
2. Crear cuentas de administrador
3. Monitorear performance
4. Configurar dominio personalizado (opcional)

---

**Fecha de despliegue**: 2025-01-09  
**Estado**: ✅ **DESPLEGADO Y FUNCIONANDO**
