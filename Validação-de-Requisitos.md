# Validação de requisitos

* Manter tarefa: O gerente da equipe consegue criar tarefas, consegue editá-las ou até mesmo excluir.

* Assumir tarefa: O membro da equipe é responsável por atribuir uma tarefa a si mesmo.

* Atribuir tarefa a um membro: O gerente da equipe consegue referenciar uma tarefa para um determinado membro.

* Finalizar tarefa: O membro da equipe é responsável por finalizar a tarefa atribuída a ele.

* Manter membros: O gerente da equipe pode colocar e excluir membros da equipe.

* Manter eventos no calendário: O gerente da equipe consegue criar eventos, consegue editá-las ou até mesmo excluir.

* Consultar eventos: O membro da equipe é responsável por prestar atenção ao calendário.

## Matriz CRUD
| Funcionalidade x Entidade |  Membro  |  Tarefa  |  Evento  |
| ---------- | ---------- | ---------- | ---------- |
|  Manter tarefa |   |  CRUD |   |
|  Atribuir tarefa |   | C |   |
|  Manter membros | CD |   |   |
|  Manter eventos |   |   | CRUD |
|  Assumir tarefa |   | R |   |
|  Finalizar tarefa |   | U |   |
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