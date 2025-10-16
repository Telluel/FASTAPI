# FastAPI - API Completa con Múltiples Endpoints

Una API completa desarrollada con FastAPI que incluye diversos endpoints para diferentes casos de uso: motocicletas, casas de empeño, conciertos, Netflix, compras, videojuegos y mascotas.

## 🚀 Características

- **10 endpoints principales** con variantes por query parameters
- **Validación de datos** con Pydantic
- **Documentación automática** con Swagger UI
- **Cálculos automáticos** (IVA, conversiones de moneda, etc.)
- **Validaciones robustas** en todos los campos

## 📋 Endpoints Disponibles

### 1. Motocicletas
- `POST /moto/{id_mecanico}` - Registrar moto con ID de mecánico
- `POST /moto_q/{id_mecanico}` - Variante con query parameters

### 2. Casas de Empeño
- `POST /casa_empeno/{id_sede}` - Registrar casa de empeño
- `POST /casa_empeno_q/{id_sede}` - Variante con query parameters

### 3. Conciertos
- `POST /concierto/{codigo_boleta}` - Registrar concierto
- `POST /concierto_q/{codigo_boleta}` - Variante con query parameters

### 4. Netflix
- `POST /netflix/{codigo}` - Registrar serie/película favorita
- `POST /netflix_q/{codigo}` - Variante con query parameters

### 5. Operaciones Matemáticas
- `GET /sumatoria` - Suma de 4 números
- `GET /convertir` - Conversión COP a USD y BRL

### 6. Compras e IVA
- `POST /compra/` - Calcular IVA de compra
- `POST /compra_q/` - Variante con query parameters

### 7. Cervezas
- `GET /cervezas` - Endpoint especial con mensaje de Bo' Rai Cho

### 8. Videojuegos
- `POST /tienda_videojuegos/` - Alquiler de PC gamers
- `POST /tienda_videojuegos_q/` - Variante con query parameters

### 9. Mascotas Enfermas
- `POST /mascota_enferma/{id_veterinario}` - Registrar mascota enferma
- `POST /mascota_enferma_q/{id_veterinario}` - Variante con query parameters

## 🛠️ Instalación y Uso

### 1. Instalar dependencias:
```bash
pip install -r requirements.txt
```

### 2. Ejecutar el servidor:
```bash
python main.py
```

O usando uvicorn directamente:
```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

## 📚 Documentación de la API

Una vez que el servidor esté ejecutándose, puedes acceder a:

- **Documentación interactiva**: http://localhost:8000/docs
- **Documentación alternativa**: http://localhost:8000/redoc

## 🧪 Ejemplos de Uso

### Registrar una motocicleta:
```bash
curl -X POST "http://localhost:8000/moto/123" \
     -H "Content-Type: application/json" \
     -d '{"marca": "Yamaha", "modelo": "YZF-R1", "cilindraje": 998}'
```

### Calcular conversión de moneda:
```bash
curl "http://localhost:8000/convertir?valor_cop=42000"
```

### Registrar mascota enferma:
```bash
curl -X POST "http://localhost:8000/mascota_enferma/456" \
     -H "Content-Type: application/json" \
     -d '{
       "nombre_mascota": "Max",
       "tipo_animal": "Perro",
       "edad": 5,
       "sintomas": "Fiebre y falta de apetito",
       "gravedad": "moderada",
       "nombre_dueño": "Juan Pérez"
     }'
```

## 🔧 Desarrollo

- El servidor corre en `http://localhost:8000` por defecto
- Usa el flag `--reload` para recarga automática durante el desarrollo
- Todas las validaciones están implementadas con Pydantic
- Cada endpoint tiene versiones con query parameters para mayor flexibilidad

## 📦 Dependencias

- **FastAPI**: Framework web moderno y rápido
- **Uvicorn**: Servidor ASGI
- **Pydantic**: Validación de datos

