# Priorização de Requisitos

1. Manter equipe: O gerente pode adicionar ou excluir membros da equipe

2. Manter tarefa: O gerente da equipe consegue criar tarefas, consegue editá-las ou até mesmo excluir.

3. Manter membros: O gerente da equipe pode colocar e excluir membros da equipe.

4. Assumir tarefa: O membro da equipe é responsável por atribuir uma tarefa a si mesmo.

5. Finalizar tarefa/Reportar problema: O membro da equipe é responsável por finalizar a tarefa atribuída a ele ou reportar qualquer problema que impeça sua conclusão.

6. Atribuir tarefa a um membro: O gerente da equipe consegue referenciar uma tarefa para um determinado membro.

7. Manter eventos no calendário: O gerente da equipe consegue criar eventos, consegue editá-las ou até mesmo excluir.

8. Consultar eventos: O membro da equipe é responsável por prestar atenção ao calendário.

## Matriz CRUD
| Funcionalidade x Entidade |  Membro  |  Tarefa  |  Evento  |
| ---------- | ---------- | ---------- | ---------- |
|  Manter tarefa |   |  CRUD |   |
|  Atribuir tarefa | RU | RU |   |
|  Manter equipe| RU |   |   |
|  Manter eventos |   |   | CRUD |
|  Assumir tarefa | RU | RU |   |
|  Finalizar tarefa | RU | RU |   |
|  Consultar eventos |   |   | R |


## Matriz Perfil x Funcionalidade
| Primeiro cabeçalho  |  Membro  | Gerente |
| ---------- | ---------- | ---------- |
|  Manter tarefa |   | X |  
|  Atribuir tarefa |   | X |  
|  Manter membros |   | X |   
|  Manter eventos |   | X |   
|  Assumir tarefa | X |   |   
|  Finalizar tarefa | X |   |   
|  Consultar eventos | X |   |

## Responsabilidades
* Tarefas: Nickolas
* Eventos: Arthur
* Membros: Vinicius