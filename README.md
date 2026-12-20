# AprendIA · CampusIA

Repositorio del curso **«Del prompt al DOI»** de CampusIA (organización `campusia-hub`).

## `asignaturas.json`

Registro único de las apps de asignatura con IA. Es la fuente de datos de la galería de AprendIA y del resto de catálogos (por ejemplo, `fborrasumh.github.io/ia` y `campusia-unphu.github.io`), que lo leen y lo filtran.

- **Una entrada por app**, con: universidad, titulación, rama, asignatura y código, ámbito (`asignatura` o `titulacion`), autores con ORCID, URL, repositorio, DOI e idiomas.
- **`galeria`**:
  - `curada`: apps en coautoría con el profesorado de cada asignatura.
  - `curso`: apps entregadas por participantes de «Del prompt al DOI». Quedan en la cuenta de GitHub de cada participante y entran al registro tras la comprobación automática (repo con `index.html` y CITATION.cff con DOI).
- **`revisar`**: campos que faltan o hay que confirmar.
- Las apps no se mueven de su repositorio: el registro solo las enlaza.

Universidades: UMH (Universidad Miguel Hernández de Elche, España), UPEC (Universidad Politécnica Estatal del Carchi, Ecuador) y UNPHU (Universidad Nacional Pedro Henríquez Ureña, República Dominicana).

Dirección académica: Fernando Borrás Rocher · [ORCID 0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573) · Licencia MIT
