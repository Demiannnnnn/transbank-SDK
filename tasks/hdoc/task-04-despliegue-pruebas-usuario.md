# TASK-HDOC-04: Despliegue/integración, pruebas

| Atributo | Detalle |
|:--|:--|
| **ID** | `HDOC-04` |
| **Estado** | ✅ (2026-12-07, Claude; cuota de agy agotada) |
| **Depende de** | HDOC-01 |
| **Rama** | `dev/hdoc-04` |
| **Prioridad** | P1 |

## 1. Contexto

Decisión del dueño (2026-11-22): `docs/` es documentación **para humanos** (técnica, legal, operativa), en
formatos PNG/SVG (diagramas) y LaTeX con su PDF y DOCX ya compilados. Sigue al pie de la letra
`.ai-context/docs-standard.md` (estándar común del ecosistema). El kit común (clase LaTeX, estilo PlantUML,
plantilla DOCX, `build-docs.sh`) está en `/Users/demian/Documents/Github/_sii/docs-kit/kit/`.
Herramientas: `plantuml` en `/Users/demian/Documents/Github/_sii/orch/bin/plantuml`, `tectonic`, `pandoc`, `dot`.

Repositorio: `transbank-SDK` (tipo: lib; API HTTP: no; interfaz de usuario: no).

## 2. Requerimientos

- **RF-01:** `docs/informes/guia-integracion/` (.tex+.pdf+.docx) según §3 (instalación, ejemplos completos, API pública, errores, versionado, publicación).
- **RF-02:** `docs/informes/informe-pruebas/` (.tex+.pdf+.docx): estrategia, suites, cobertura por módulo, casos críticos, CI y resultados REALES (corre las suites y pega cifras reales).

## 3. Reglas

- **Nada inventado:** versiones, rutas, tablas, endpoints, variables y cantidades de tests se obtienen leyendo el
  repositorio (Cargo.toml/package.json, migraciones, código, CI, `.env.example`, `tasks/`). Lo no implementado se
  declara "planificado (TASK-XXX)". Cifras legales (tasas, topes, plazos) con fuente y fecha.
- No cambies código de producto (salvo lo que pida explícitamente esta tarea). No borres contenido: mover sí.
- Corre `docs/build-docs.sh` y `docs/build-docs.sh --check`; los PDF/DOCX/PNG/SVG generados se commitean.
- Revisa visualmente al menos la primera y una página interior de cada PDF (convierte a PNG si necesitas mirar)
  para detectar texto desbordado, figuras ilegibles o caracteres rotos; corrige antes de commitear.

## 4. Criterios de aceptación

- [x] Documentos compilados en PDF y DOCX y enlazados desde la tabla Documentación del README.
- [x] `docs/build-docs.sh --check` pasa; verificación de AGENTS.md sin regresiones.
- [x] Reporte con la salida real de los comandos y la lista de archivos generados (con número de páginas de cada PDF).

## Reporte

- `docs/informes/guia-integracion/` (8 páginas): crates, instalación y features, conceptos (LINK-03, rangos),
  tabla de operaciones con códigos de función (verificados en `function_codes.rs`), **ejemplo de cobro sin doble
  cobro** y **prueba con el simulador**, ambos compilados en un proyecto aparte contra `crates/` (la prueba se
  ejecutó: 1 passed), CLI `tbk-pos` (flags y subcomandos leídos de `main.rs`, códigos de salida 0/1/2/64),
  tabla de `Error`, versionado y publicación.
- `docs/informes/informe-pruebas/` (7 páginas): estrategia, resultados por suite, unitarias por módulo, casos
  críticos con nombres de prueba y su ID, CI y brechas.
- `cargo test --workspace --all-features --no-fail-fast` (macOS): **405 pasan** = transbank-pos 75 + 186 + 33
  doc-tests; CLI 9 + 46; simulador 6 + 44 + 6 doc-tests. 0 fallan, 0 ignoradas. CI de `develop-AGENTS` en verde.
- **Corrección:** los informes legal y de seguridad (HDOC-03) decían 312 pruebas (207/55/50), cifra salida de
  contar `#[test]` en el código. La ejecución real da 366 (261/55/50) + 39 doc-tests; se corrigieron
  (versión 1.1 en su control de versiones).
- `bash docs/build-docs.sh` → 4 generados; `--check` OK; PDF/DOCX versionados (convención del repo). Revisadas
  portada y páginas interiores.
