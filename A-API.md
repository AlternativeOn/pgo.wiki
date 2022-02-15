# Como a API funciona?
Até o momento, tudo que está escrito aqui é o que foi descoberto sobre a API, já que ela não tem nenhuma documentação. Quando for fazer uma requisição para a API, você deve prover um header HTTP com o nome `Authorization` e com o valor `Bearer TOKEN`, em que você substitui 'TOKEN' com sua token do Positivo. Para obter a sua token, veremos no próximo capitulo.

## Como obter sua token
Faça uma requisição para `https://sso.specomunica.com.br/connect/token` com o tipo de conteúdo `application/x-www-form-urlencoded` com o seguinte formulário:

Valor | Valor
| --- | --- |
| username | usuário do positovo |
| password | senha do positivo |
| grant_type | password |
| client_id | hubpsd |
| client_secret | DA5730D8-90FF-4A41-BFED-147B8E0E2A08 |
| scope | openid%20offline_access%20integration_info |
