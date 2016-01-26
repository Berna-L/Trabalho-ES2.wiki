# Branches  

Foram definidas o uso de 4 branches. 2 voltadas para o desenvolvimento(compartilhada pelos dois times da iteração), 1 de homologação e 1 de produção.  
* As branches de **desenvolvimento** serão utilizadas pelos times para realizarem o commit de suas alterações de código. Essa é a branch que sofrerá o maior número de alterações.  
* A branch de **homologação** deverá conter os merges das duas branches de desenvolvimento, a fim de resolver conflitos gerados pelo código dos dois times. A aplicação desta branch passará por validação do gerente para verificação de atendimento ou não dos requisitos e reportagem de bugs. Também será nessa branch que serão realizados os testes unitários.  
* A branch de **produção** somente poderá ser manipulada pelo gerente. Só haverá merge da branch de homologação. O merge deverá ser realizado após a validação do gerente. 
  
  
# Padrão de commit  
  
As mensagens do commits do código desenvolvido deverão seguir um padrão para facilitar a gerência de configuração.  
Cadastrarei no GitHub issues associadas as tarefas cadastradas no Redmine. Cada issue tem um ticket associado, que é um número parecido com **#XXXX**.  
  
Dito isto, as mensagens deverão obedecer o seguinte padrão:  
  
* Caso o commit não finalize uma tarefa,isto é, esteja apenas relacionado à uma tarefa, utiliza-se:  
git commit -m "**REFS #XXXX** por **NickDoDesenvolvedor** : _Mensagem qualquer que o desenvolvedor queira_"  
  
* Para um commit que finalize uma tarefa, o padrão é:  
git commit -m "**CLOSES #XXXX** por **NickDoDesenvolvedor** : _Mensagem qualquer que o desenvolvedor queira_"