# Diagrama de implantação
Este é o Diagrama de Implantação do HomeTech:

![img](https://cdn.discordapp.com/attachments/915620492721926177/953721449443631124/unknown.png)

A aplicaçãou Mobile (cliente) se comunicará com o servidor (REST API) através de requisições. Este servidor de aplicação está implantado em um serviço, e irá comunicar-se com o banco de dados, que deve estar separado. Assim, alterações no cliente, servidor de aplicação ou banco de dados não afetam diretamente as outras camadas citadas, desde que bem definidas as independências.