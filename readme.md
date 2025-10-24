# 🧪 Laboratorio de Historia Clínica Interoperable (HL7 FHIR R4 + PostgreSQL + Docker)

## 📘 Objetivo
Desplegar un entorno reproducible para experimentación y pruebas con interoperabilidad clínica, integrando:

- **PostgreSQL**: almacenamiento de datos maestros y vistas analíticas.  
- **Servidor HAPI FHIR (R4)**: publicación de recursos clínicos vía REST API.  
- **Contenedor Python**: validación y control de calidad de datos, generación de informes HTML.  
- *(Opcional)* **dbt**: pruebas de integridad y validación de reglas de negocio.

El laboratorio permite evidenciar el flujo completo:
> **Carga de datos → Publicación FHIR → Consultas → Validación → Verificación**

---

## 🧩 Arquitectura y Componentes

| Componente | Descripción |
|-------------|-------------|
| **PostgreSQL** | Base de datos relacional para maestros, staging y vistas analíticas |
| **HAPI FHIR Server (R4)** | Servidor FHIR que expone endpoints RESTful para recursos clínicos |
| **Python (contenedor)** | Scripts de validación de calidad de datos y generación de reportes HTML |
| **dbt (opcional)** | Validación adicional de modelos y reglas de negocio |

---

## 📂 Estructura de Carpetas (Sugerida)

.
├── docker-compose.yml
├── .env
├── sql/
│ ├── init.sql # Definición de esquema y tablas
│ ├── seed.sql # Carga de datos de ejemplo
│ └── views.sql # Vistas analíticas (ejemplo HTA + medicación)
│
├── fhir/
│ ├── patient-123.json
│ ├── encounter-enc1.json
│ ├── condition-hta-1.json
│ ├── medicationstatement-1.json
│ └── observation-vitals-1.json
│
├── scripts/
│ ├── publicar_fhir.sh
│ ├── publicar_fhir.ps1
│ └── verificar_fhir.sh
│
├── validation/
│ ├── validate.py
│ ├── config.yaml
│ └── output/
│ └── report.html
│
├── dbt/ (opcional)
│ ├── dbt_project.yml
│ ├── models/
│ └── tests/
│
└── README.md

yaml
Copiar código

---

## ⚙️ Requisitos

- **Docker** y **Docker Compose**
- **curl** o **PowerShell**
- **Python 3.10+** *(solo si ejecutas validación fuera del contenedor)*
- Acceso a puertos:
  - `8080` → HAPI FHIR Server  
  - `5432` → PostgreSQL

---

## 🔐 Variables de Entorno (`.env`)

```bash
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=ehr
FHIR_BASE_URL=http://localhost:8080/fhir
🚀 Inicio Rápido
Clonar o copiar el repositorio:

bash
Copiar código
git clone https://github.com/tuusuario/lab-hce-fhir.git
cd lab-hce-fhir
Crear archivo .env con las variables anteriores.

Levantar los servicios:

bash
Copiar código
docker compose up -d
Verificar salud del entorno:

FHIR UI → http://localhost:8080

PostgreSQL →

bash
Copiar código
psql -h localhost -p 5432 -U postgres -d ehr
🧱 Inicialización de Base de Datos
Ejecutar los scripts dentro del contenedor PostgreSQL:

bash
Copiar código
docker exec -i <postgres_container> psql -U postgres -d ehr -f /sql/init.sql
docker exec -i <postgres_container> psql -U postgres -d ehr -f /sql/seed.sql
Verificar:

sql
Copiar código
SELECT COUNT(*) FROM pacientes;
SELECT COUNT(*) FROM condiciones;
🧮 Ejemplo de Vista Analítica
sql/views.sql

sql
Copiar código
CREATE VIEW vw_pacientes_hta_meds_activos AS
SELECT
  p.id_paciente,
  p.nombre_completo,
  c.codigo AS codigo_condicion,
  c.estado_clinico,
  m.codigo_medicamento,
  m.estado AS estado_medicamento
FROM condiciones c
JOIN pacientes p ON p.id_paciente = c.id_paciente
LEFT JOIN estados_medicamento m ON m.id_paciente = p.id_paciente AND m.estado = 'activo'
WHERE c.codigo IN ('I10','I11','I12','I13','I15')
  AND c.estado_clinico = 'activo';
Consultar:

sql
Copiar código
SELECT * FROM vw_pacientes_hta_meds_activos;
🌐 Publicación de Recursos FHIR
Orden recomendado:

Patient (123)

Encounter (enc1)

Condition (hta-1)

MedicationStatement (ms-1)

Observation (obs-v1)

Con curl
bash
Copiar código
curl -X PUT -H "Content-Type: application/fhir+json" \
     --data @fhir/patient-123.json \
     http://localhost:8080/fhir/Patient/123
(Repetir para Encounter, Condition, MedicationStatement, Observation)

Con PowerShell
powershell
Copiar código
Invoke-WebRequest -Method Put -Uri "$env:FHIR_BASE_URL/Patient/123" `
  -ContentType "application/fhir+json" -InFile "fhir/patient-123.json"
🔎 Verificación de Recursos FHIR
bash
Copiar código
# Paciente
curl http://localhost:8080/fhir/Patient/123

# Encuentros por paciente
curl "http://localhost:8080/fhir/Encounter?patient=Patient/123"

# Condición HTA
curl "http://localhost:8080/fhir/Condition?patient=Patient/123&code=I10"

# Medicamentos activos
curl "http://localhost:8080/fhir/MedicationStatement?patient=Patient/123&status=active"

# Observaciones
curl "http://localhost:8080/fhir/Observation?patient=Patient/123"

# Exportar todo (Bundle)
curl http://localhost:8080/fhir/Patient/123/\$everything

# Historial de cambios
curl http://localhost:8080/fhir/Patient/123/_history
✅ Validación y Calidad de Datos
Desde el contenedor Python:

bash
Copiar código
docker exec -it <python_container> python /validation/validate.py \
  --config /validation/config.yaml \
  --out /validation/output/report.html
Luego abrir:

bash
Copiar código
validation/output/report.html
Sugerencias de validación:

Completitud de campos obligatorios.

Unicidad de identificadores.

Códigos válidos (CIE-10, LOINC, etc.).

Fechas coherentes y formatos correctos.
