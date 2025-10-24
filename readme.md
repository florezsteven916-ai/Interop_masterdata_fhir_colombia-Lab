Laboratorio de Historia Clínica Interoperable (HL7 FHIR R4, PostgreSQL, Docker)
Objetivo
Desplegar un entorno reproducible que integra:
Base de datos relacional (PostgreSQL) para datos maestros.
Servidor HAPI FHIR (R4) para publicar recursos clínicos.
Scripts de validación de calidad de datos y reportes.

Evidenciar el flujo completo: carga de datos, publicación FHIR, consultas, validación y verificación.
Arquitectura y componentes
PostgreSQL: almacenamiento de maestros y vistas de análisis.
HAPI FHIR Server (R4): endpoint REST para recursos FHIR.
Contenedor Python: validación/calidad de datos y generación de reporte HTML.
Opcional: dbt para pruebas de integridad y reglas de negocio.
Estructura de la carpeta raíz (sugerida)
docker-compose.yml
.env
sql/
init.sql (esquema/tablas)
seed.sql (datos de ejemplo)
views.sql (vistas analíticas)

fhir/
patient-123.json
encounter-enc1.json
condition-hta-1.json
medicationstatement-1.json
observation-vitals-1.json

scripts/
publish_fhir.sh
publish_fhir.ps1
verify_fhir.sh

validation/
validate.py
config.yaml
output/report.html

dbt/ (opcional)
dbt_project.yml
models/
tests/

README.md
Requisitos
Docker y Docker Compose
curl o PowerShell
Python 3.10+ (si ejecutas validación fuera del contenedor)
Acceso a puertos: 8080 (HAPI FHIR), 5432 (PostgreSQL)
Variables de entorno (.env)
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=ehr
FHIR_BASE_URL=http://localhost:8080/fhir
Inicio rápido

Clonar/copiar la carpeta y situarte en la raíz.

Crear .env con las variables anteriores.

Levantar servicios:
docker compose up -d


Verificar salud:
FHIR UI: http://localhost:8080
PostgreSQL: psql -h localhost -p 5432 -U postgres -d ehr

Inicialización de base de datos
Ejecutar scripts:
docker exec -i <postgres_container> psql -U postgres -d ehr -f /sql/init.sql
docker exec -i <postgres_container> psql -U postgres -d ehr -f /sql/seed.sql

Verificar:
psql> SELECT COUNT(*) FROM patients;
psql> SELECT COUNT(*) FROM conditions;

Vista de pacientes hipertensión y medicamentos activos (ejemplo en sql/views.sql)

CREATE VIEW vw_pacientes_hta_meds_activos AS
SELECT p.patient_id, p.full_name, c.code AS condition_code, c.clinical_status,
m.medication_code, m.status AS med_status
FROM conditions c
JOIN patients p ON p.patient_id = c.patient_id
LEFT JOIN medication_statements m
ON m.patient_id = p.patient_id AND m.status = 'active'
WHERE c.code IN ('I10','I11','I12','I13','I15')
AND c.clinical_status = 'active';


Consultar:

psql> SELECT * FROM vw_pacientes_hta_meds_activos;

Publicación de recursos FHIR
Orden recomendado

Patient (ID fijo: 123)

Encounter (referencia a Patient/123)

Condition (HTA) (referencia a Patient/123)

MedicationStatement (referencia a Patient/123)

Observation (signos vitales) (referencia a Patient/123)

Con curl (PUT para IDs fijos)
Patient:
curl -X PUT -H "Content-Type: application/fhir+json" --data @fhir/patient-123.json http://localhost:8080/fhir/Patient/123

Encounter:
curl -X PUT -H "Content-Type: application/fhir+json" --data @fhir/encounter-enc1.json http://localhost:8080/fhir/Encounter/enc1

Condition:
curl -X PUT -H "Content-Type: application/fhir+json" --data @fhir/condition-hta-1.json http://localhost:8080/fhir/Condition/hta-1

MedicationStatement:
curl -X PUT -H "Content-Type: application/fhir+json" --data @fhir/medicationstatement-1.json http://localhost:8080/fhir/MedicationStatement/ms-1

Observation:
curl -X PUT -H "Content-Type: application/fhir+json" --data @fhir/observation-vitals-1.json http://localhost:8080/fhir/Observation/obs-v1

Con PowerShell (Invoke-WebRequest)
Invoke-WebRequest -Method Put -Uri "$env:FHIR_BASE_URL/Patient/123" -ContentType "application/fhir+json" -InFile "fhir/patient-123.json"
Repetir para Encounter, Condition, MedicationStatement y Observation cambiando el recurso y archivo.
Verificación FHIR
Paciente:
curl http://localhost:8080/fhir/Patient/123

Encounter por paciente:
curl "http://localhost:8080/fhir/Encounter?patient=Patient/123"

Condition HTA:
curl "http://localhost:8080/fhir/Condition?patient=Patient/123&code=I10"

Meds activos:
curl "http://localhost:8080/fhir/MedicationStatement?patient=Patient/123&status=active"

Observation:
curl "http://localhost:8080/fhir/Observation?patient=Patient/123"

Exportar todo (Bundle):
curl http://localhost:8080/fhir/Patient/123/$everything

Historial de cambios:
curl http://localhost:8080/fhir/Patient/123/_history

Validación y calidad de datos
Desde el contenedor Python:
docker exec -it <python_container> python /validation/validate.py --config /validation/config.yaml --out /validation/output/report.html

Abrir validation/output/report.html para evidencias.
Sugerido: reglas de completitud, unicidad, dominios válidos (códigos CIE-10), fechas válidas.
