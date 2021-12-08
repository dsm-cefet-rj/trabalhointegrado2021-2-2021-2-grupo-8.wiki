# Priorização de Requisitos

1. Manter equipe: O gerente pode criar e excluir uma equipe, além de adicionar ou excluir membros dela.

2. Manter tarefa: O gerente da equipe consegue criar tarefas, consegue editá-las ou até mesmo excluir.

3. Assumir tarefa: O membro da equipe é responsável por atribuir uma tarefa a si mesmo.

4. Finalizar tarefa/Reportar problema: O membro da equipe é responsável por finalizar a tarefa atribuída a ele ou reportar qualquer problema que impeça sua conclusão.

5. Atribuir tarefa a um membro: O gerente da equipe consegue referenciar uma tarefa para um determinado membro.

6. Manter eventos no calendário: O gerente da equipe consegue criar eventos, consegue editá-las ou até mesmo excluir.

7. Consultar eventos: O membro da equipe é responsável por prestar atenção ao calendário.

## Matriz CRUD
| Funcionalidade x Entidade |  Equipe  |  Tarefa  |  Evento  |
| ---------- | ---------- | ---------- | ---------- |
|  Manter tarefa |   |  CRUD |   |
|  Atribuir tarefa |  | RU |   |
|  Manter equipe| CRUD |   |   |
|  Manter eventos |   |   | CRUD |
|  Assumir tarefa |  | RU |   |
|  Finalizar tarefa |  | RU |   |
|  Consultar eventos |   |   | R |


## Matriz Perfil x Funcionalidade
| Primeiro cabeçalho  |  Membro | Gerente |
| ---------- | ---------- | ---------- |
|  Manter tarefa |   | X |  
|  Atribuir tarefa |   | X |  
|  Manter equipe|   | X |   
|  Manter eventos |   | X |   
|  Assumir tarefa | X |   |   
|  Finalizar tarefa | X |   | 
|  Reportar problema | X |   | 
|  Consultar eventos | X |   |

## Responsabilidades
* Tarefas: Nickolas
* Eventos: Arthur
* Equipe: Vinicius