Welcome to the TISI wiki!

# Rotas 
Essas são as rotas possíveis ( por enquanto ) que estão no arquivo model.js. 


_POST /createProjeto_
- Cria um novo Projeto

_GET /retrieveProjeto_
- Obtem todos informações sobre um Projeto

_PUT /updateProjeto_
- Atualiza as informações de um Projeto

_DELETE /deleteProjeto_
- Deleta um Projeto

_POST /createTarefa_
- Cria um nova Tarefa

_GET /retrieveTarefa_
- Obtem todos informações sobre uma Tarefa

_PUT /updateTarefa_
- Atualiza as informações de uma Tarefa

_DELETE /deleteTarefa_
- Deleta uma Tarefa

_POST /createSubtarefa
- Cria um nova Subtarefa

_GET /retrieveSubtarefa_
- Obtem todos informações sobre uma Subtarefa

_PUT /updateSubtarefa_
- Atualiza as informações de uma Subtarefa

_DELETE /deleteSubtarefa_
- Deleta uma Subtarefa


_POST /createUsuario_
- Cria um novo Usuario

_GET /retrieveUsuario_
- Obtem todos informações sobre um Usuario

_PUT /updateUsuario_
- Atualiza as informações de um Usuario

_DELETE /deleteUsuario_
- Deleta um Usuario

_PUT /retrieveProjetos_Usuario_
- Seleciona todos os Projetos do Usuario

_POST /retrieveTarefas_Usuario_
- Seleciona todas Tarefas do Usuario, ordenadas pelaPrioridade

_POST /retrieveSubtarefas_Usuario_
- Seleciona todas Subtarefas do Usuario, ordenadas pela Prioridade

_POST /retrieveProjetosFinalizados_Usuario_ 
- Seleciona todos os Projetos já finalizados pelo Usuario

_POST /retrieveTarefasFinalizadas_Usuario_
- Seleciona todas as Tarefas já finalizadas pelo Usuario

_POST /retrieveSubtarefasFinalizadas_Usuario_
- Seleciona todas Subtarefas já finalizadas pelo Usuario

_POST /retrieveTarefasFinalizadasUsuario_Projeto_
- Seleciona todas as Tarefas já finalizadas pelo Usuario dentro de um Projeto

_POST /retrieveSubtarefasFinalizadasUsuario_Projeto_
- Seleciona todas as Subtarefas já finalizadas pelo Usuario dentro de um Projeto

_POST /CancelaProjeto_Usuario_
- Cancela um Projeto de um Usuaario, incluindo todas as Tarefas e Subtarefas

_POST /CancelaTarefa_Usuario_
- Cancela uma Tarefa de um Usuario dentro de um Projeto, incluindo todas Subtarefas

_POST /CancelaSubtarefa_Usuario_
- Cancela uma Subtarefa de um Usuario, dentro de Tarefa











