# Branches  

Foram definidas o uso de 4 branches. 2 voltadas para o desenvolvimento(compartilhada pelos dois times da iteração), 1 de homologação e 1 de produção.  
* As branches de **desenvolvimento** serão utilizadas pelos times para realizarem o commit de suas alterações de código. Essa é a branch que sofrerá o maior número de alterações.  
* A branch de **homologação** deverá conter os merges das duas branches de desenvolvimento, a fim de resolver conflitos gerados pelo código dos dois times. A aplicação desta branch passará por validação do gerente para verificação de atendimento ou não dos requisitos e reportagem de bugs. Também será nessa branch que serão realizados os testes unitários.  
* A branch de **produção** somente poderá ser manipulada pelo gerente. Só haverá merge da branch de homologação. O merge deverá ser realizado após a validação do gerente. 
