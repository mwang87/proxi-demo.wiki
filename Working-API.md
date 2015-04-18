| Peptide        | Protein           | Mod  | Dataset API | Peptide API | PSM API | Protein |
|:------:|:------:|:-----:|:-----:|:-----:|:-----:|:-----:|
| 0 | 0 | 0 | | | |
| 1 | 0 | 0 | /peptide/:peptide/dataset/list | /peptide/:peptide/peptide/list | /peptide/:peptide/psm/list |
| 0 | 1 | 0 | /protein/:protein/dataset/list | /protein/:protein/peptide/list | /protein/:protein/psm/list |
| 0 | 0 | 1 | /modification/:mod/dataset/list | /modification/:mod/peptide/list | /modification/:mod/psm/list |
| 1 | 1 | 0 | /peptide/:peptide/protein/:protein/dataset/list | /peptide/:peptide/protein/:protein/peptide/list | /peptide/:peptide/protein/:protein/psm/list |
| 1 | 0 | 1 | /peptide/:peptide/modification/:mod/dataset/list | /peptide/:peptide/modification/:mod/peptide/list | /peptide/:peptide/modification/:mod/psm/list |
| 0 | 1 | 1 | /protein/:protein/modification/:mod/dataset/list | /protein/:protein/modification/:mod/peptide/list | /protein/:protein/modification/:mod/psm/list |
| 1 | 1 | 1 | /peptide/:peptide/protein/:protein/modification/:mod/dataset/list | /peptide/:peptide/protein/:protein/modification/:mod/peptide/list | /peptide/:peptide/protein/:protein/modification/:mod/psm/list |


Sample URLs:


| Peptide        | Protein           | Mod  | Dataset API | Peptide API | PSM API | Protein |
|:------:|:------:|:-----:|:-----:|:-----:|:-----:|:-----:|
| 0 | 0 | 0 | | | |
| 1 | 0 | 0 | [link](http://localhost:3001/peptide/AAIAALDGQSLPR/dataset/list) |  | [link](http://localhost:3001/peptide/AAIAALDGQSLPR/psm/list) |
| 0 | 1 | 0 | [link](http://localhost:3001/protein/1/dataset/list) | [link](http://localhost:3001/protein/1/peptide/list) | [link](http://localhost:3001/protein/1/psm/list) |
| 0 | 0 | 1 | [link](http://localhost:3001/modification/1/dataset/list) | [link](http://localhost:3001/modification/1/peptide/list) | [link](http://localhost:3001/modification/1/psm/list) |
| 1 | 1 | 0 | [link](http://localhost:3001/protein/1/peptide/AAIAALDGQSLPR/dataset/list) | /peptide/:peptide/protein/:protein/peptide/list | /peptide/:peptide/protein/:protein/psm/list |
| 1 | 0 | 1 | [link](http://localhost:3001/peptide/AAIAALDGQSLPR/modification/1/dataset/list) | /peptide/:peptide/modification/:mod/peptide/list | /peptide/:peptide/modification/:mod/psm/list |
| 0 | 1 | 1 | /protein/:protein/modification/:mod/dataset/list | /protein/:protein/modification/:mod/peptide/list | /protein/:protein/modification/:mod/psm/list |
| 1 | 1 | 1 | /peptide/:peptide/protein/:protein/modification/:mod/dataset/list | /peptide/:peptide/protein/:protein/modification/:mod/peptide/list | /peptide/:peptide/protein/:protein/modification/:mod/psm/list |