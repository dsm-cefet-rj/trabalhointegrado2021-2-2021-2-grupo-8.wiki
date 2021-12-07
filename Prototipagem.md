# Project Simple - Gerenciador de equipes
# Business Case
Equipes precisavam se manter atualizadas olhando planilhas para decidir quais seriam suas tarefas em tal dia. Porém, com o desenvolvimento de técnicas foi reparado que muitas das vezes isso torna-se ineficiente já que há bastante tempo gasto em todo o processo. Portanto, o sistema Project Simple - Gerenciador de equipes, visa tornar tudo mais rápido e eficiente trazendo uma plataforma online com diversas ferramentas.

# Processo de negócio principal
O usuário autenticado como gerente adiciona membros a sua equipe através da opção, após isso, ele pode adicionar tarefas (nome, descrição e urgência) a serem feitas numa lista. Os membros da equipe, por sua vez, podem aceitar as tarefas disponíveis diretamente na tela inicial. O gerente tem acesso às tarefas que estão paradas e as tarefas em andamento, podendo atribuir uma tarefa para um membro específico da equipe. Ao concluir uma tarefa, o membro da equipe pode comunicar sua conclusão ao gerente. Caso a tarefa não tenha sido concluída por qualquer motivo, o membro da equipe pode desistir da tarefa e comunicar, através de um relatório, o motivo da desistência. Além disso o gerente pode manter um calendário com eventos importantes (como reuniões ou prazos de entrega) que é compartilhado com os membros da equipe.

# Entidades
* Membro
* Tarefa
* Evento

# Casos de uso: 

1. Gerente da equipe (11 casos de uso)

* Manter tarefa (4 casos de uso - CRUD)
* Atribuir tarefa a um membro
* Manter membros ( 2 casos de uso - Adicionar membros e excluir membros)
* Manter eventos no calendário (4 casos de uso - CRUD)

2. Membros da equipe ( 3 casos de uso)

* Assumir tarefa (Read)
* Finalizar tarefa (Update)
* Consultar eventos