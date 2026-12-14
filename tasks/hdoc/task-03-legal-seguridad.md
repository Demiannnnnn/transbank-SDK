# TASK-HDOC-03: Informe legal e informe de seguridad

| Atributo | Detalle |
|:--|:--|
| **ID** | `HDOC-03` |
| **Estado** | ✅ (2026-12-07, Claude; cuota de agy agotada) |
| **Depende de** | HDOC-01 |
| **Rama** | `dev/hdoc-03` |
| **Prioridad** | P1 |

## 1. Contexto

Decisión del dueño (2026-11-22): `docs/` es documentación **para humanos** (técnica, legal, operativa), en
formatos PNG/SVG (diagramas) y LaTeX con su PDF y DOCX ya compilados. Sigue al pie de la letra
`.ai-context/docs-standard.md` (estándar común del ecosistema). El kit común (clase LaTeX, estilo PlantUML,
plantilla DOCX, `build-docs.sh`) está en `/Users/demian/Documents/Github/_sii/docs-kit/kit/`.
Herramientas: `plantuml` en `/Users/demian/Documents/Github/_sii/orch/bin/plantuml`, `tectonic`, `pandoc`, `dot`.

Repositorio: `transbank-SDK` (tipo: lib; API HTTP: no; interfaz de usuario: no).

## 2. Requerimientos

- **RF-01:** `docs/informes/informe-legal/informe-legal.tex` (+ PDF + DOCX): marco normativo chileno aplicable al
  dominio de este repositorio, ley por ley (artículos, obligación, cómo la cumple el software con referencia a
  módulo/archivo, evidencia, brechas y riesgos) y matriz de cumplimiento, según §3 del estándar. Incluye
  protección de datos (Ley 19.628 y Ley 21.719 con su vigencia), ciberseguridad (Ley 21.663) y las normas
  específicas del dominio. Usa `.ai-context/constraints.md`, `docs/md/` (incl. textos legales existentes) y
  la carpeta `legal/` si existe. Aviso visible: no constituye asesoría legal; requiere validación de abogado.
- **RF-02:** `docs/informes/informe-seguridad/informe-seguridad.tex` (+ PDF + DOCX): STRIDE, activos,
  superficies, controles implementados con referencia a IDs `SEC-*`/equivalentes y al código, cifrado,
  secretos, auditoría, respuesta a incidentes, brechas.

## 3. Reglas

- **Nada inventado:** versiones, rutas, tablas, endpoints, variables y cantidades de tests se obtienen leyendo el
  repositorio (Cargo.toml/package.json, migraciones, código, CI, `.env.example`, `tasks/`). Lo no implementado se
  declara "planificado (TASK-XXX)". Cifras legales (tasas, topes, plazos) con fuente y fecha.
- No cambies código de producto (salvo lo que pida explícitamente esta tarea). No borres contenido: mover sí.
- Corre `docs/build-docs.sh` y `docs/build-docs.sh --check`; los PDF/DOCX/PNG/SVG generados se commitean.
- Revisa visualmente al menos la primera y una página interior de cada PDF (convierte a PNG si necesitas mirar)
  para detectar texto desbordado, figuras ilegibles o caracteres rotos; corrige antes de commitear.

## 4. Criterios de aceptación

- [ ] Ambos informes compilados; cada afirmación de cumplimiento apunta a código, test o documento.
- [ ] Brechas declaradas honestamente.
- [ ] `docs/build-docs.sh --check` pasa; verificación de AGENTS.md sin regresiones.
- [ ] Reporte con la salida real de los comandos y la lista de archivos generados (con número de páginas de cada PDF).

## Reporte

- `docs/informes/informe-legal/` (8 páginas): rol del SDK (no procesa pagos; el comercio contrata con Transbank),
  Ley 19.496 (doble cobro, resultado honesto, montos), PCI DSS (contractual), Leyes 20.009/21.234, DL 825 art. 54
  (voucher; aplica al comercio), Leyes 19.628/21.719 (vigencia desde diciembre de 2026, a confirmar), Ley 21.663,
  licencias y marca (LEG-01..04). Matriz de 11 filas y 4 brechas. Aviso legal estándar.
- `docs/informes/informe-seguridad/` (7 páginas): activos, superficies, STRIDE con 10 amenazas (ID + archivo +
  prueba), controles, trazas, respuesta a incidentes y 4 brechas.
- Verificado en el código: redacción `<redacted N chars>` (`message/responses.rs`, prueba incluida), `json.rs` de la
  CLI con `--show-voucher`, `confirm`/`--yes`, `--allow-remote` y loopback (`transbank-pos-sim/src/tcp.rs`),
  `MAX_LIST_FRAMES` 10 000 (`exchange.rs`), lints `forbid/deny`, 312 `#[test]` (207/55/50) y 6 `proptest`. **Corregido en HDOC-04:** la ejecución real da 366 pruebas (261/55/50) + 39 doc-tests; los informes se actualizaron.
- **Hallazgos:** sin `cargo audit`/`cargo deny`/escaneo de secretos en CI; sin `SECURITY.md`; HW-01 pendiente.
- `bash docs/build-docs.sh` → 2 generados; `--check` OK. PDF y DOCX versionados (convención actual del repo; sin
  DOCOPS-01). Revisadas portada y páginas interiores.
