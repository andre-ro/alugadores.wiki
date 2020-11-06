## Cadastro
Nesta tela a interface de registro contida na classe cliente deve receber os dados dos campos: Nome, Email, CPF e Senha para iniciar o processo de registro. 

**Nome:** O campo recebe uma string que servirá como identificador nominal do cliente

**Email:** O campo recebe uma string, de estrutura *exemplo123*@*provedor*.com, que servirá de contato primário entre a empresa Alugadores e ou usuário

**CPF:** O campo recebe um int, de estrutura 00000000000 mas que é representada como 000.000.000-00, que servirá como index do banco de dados e recurso para a verificação de validade da conta.

**Senha:** O campo recebe uma string de no mínimo 8 e máximo de 32 dígitos que deve conter ao menos um número, uma letra maiuscula e um caracter especial.

Com esses dados a interface deve verificar o banco de dados da empresa Alugadores para que o cadastro seja válido. Uma vez verificado o cadastro a interface enviará para o Email registrado com um formulario de verificação de senha e email. 

## Login
Nesta tela a interface de login contida na classe de usuário deve receber os dados dos campos: Nome e Senha.

O sistema deve verificar se os dados dos campos condizem com dados do banco de dados e liberar o acesso para o cliente.

![](https://i.ibb.co/cwkx7KX/Cadastro-Telas.png)

