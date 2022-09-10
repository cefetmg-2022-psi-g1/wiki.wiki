# Detalhamento dos Requisitos Funcionais
## Diagrama de Casos de Uso (Diagrama de Contexto)
> ![Diagrama dos casos de uso](https://user-images.githubusercontent.com/63885146/189469284-3714263a-d5f0-4b1d-8b44-e3bdd6bdb212.png)

## Descrição em Alto Nível dos Casos de Uso
|#| Código e Nome | Descrição |
|:-:|:-|:-|
| 1 | CSU01 - Conversor via texto | O usuário converte um texto para Braile |
| 2 | CSU02 - Criar conta | O usuário cria uma conta no sistema |
| 3 | CSU03 - Conversor via desenho | Desenha elemento químico e o converte para Braile |
| 4 | CSU04 - Conversor de elementos químicos | O usuário converte elementos químicos para braile |

## Detalhamento Essencial do Caso de Uso CSU01 - Conversor via texto
> Precondições:

> Fluxo normal: <br>
> 1 - O usuário digita o texto no campo de entrada <br>
> 2 - O usuário clica no botão para traduzir <br>
> 3 - O sistema traduz o texto digitado e o exibe na caixa de saída <br>
> 4 - O usuário pode copiar o texto traduzido <br>

> Extensões: <br>
> 1a - O usuário pode requisitar o teclado digital do sistema para inserir caracteres especiais <br>
> 2a - O sistema verifica se o texto digitado está dentro do limite de caracteres <br>
> 2b - O sistema verifica se existem caracteres inválidos no texto digitado <br>
> 4a - O usuário pode fazer o download do texto traduzido em arquivo .pdf <br>

## Detalhamento Essencial do Caso de Uso CSU02 - Criar conta
> Precondições:

> Fluxo normal: <br>
> 1 - O usuário digita o seu e-mail <br>
> 2 - O usuário digita sua nova senha de acesso <br>
> 3 - O usuário digita novamente sua nova senha <br>
> 4 - O usuário clica no botão “criar conta” <br>
> 5 - Sistema cria conta <br>
> 6 - O usuário é automaticamente logado em sua conta <br>

> Extensões: <br>
> 1a - Se o texto digitado não estiver no formato e-mail, pedir um e-mail válido <br>
> 2a - Se a senha informada diferir dos requisitos solicitados para uma senha, pedir uma senha válida <br>
> 3a - Se a transcrição da senha diferir da senha do campo anterior, informar que as senhas não são iguais e pedir que o usuário a redigite <br>

## Detalhamento Essencial do Caso de Uso CSU03 - Conversor via desenho
> Precondições: 

> Fluxo normal: <br>
> 1 - O usuário invés de digitar a molécula poderia fazer ela pelos recursos que seriam dados para ela, através do teclado virtual <br>
> 2 - O usuário poderia arrastar para diferentes posições por exemplo as ligações, ajustando qual seria a posição correta dela <br>
> 3 - Após terminar o desenho o usuário clicará em traduzir <br>
> 4 - O sistema traduz o texto digitado e o exibe na caixa de saída <br>
> 5 - O usuário pode copiar o texto traduzido <br>

> Extensões: <br>
> 1a - O usuário só poderá desenhar a partir dos recursos dados no teclado digital do sistema  <br>
> 2a - O sistema verifica se o texto digitado está dentro do limite de caracteres <br>
> 3a - O sistema verifica se existem caracteres inválidos no texto digitado <br>
> 4a - O usuário pode fazer o download do texto traduzido em arquivo .pdf <br>

## Detalhamento Essencial do Caso de Uso CSU04 - Conversor de elementos químicos
> Precondições: 

> Fluxo normal: <br>
> 1 - O usuário entra na aba elementos químicos do menu <br>
> 2 - O usuário digita o elemento químico a ser traduzido <br>
> 3 - O usuário clica no botão para traduzir <br>
> 4 - O sistema traduz o texto digitado para braille e o exibe na caixa de saída <br>
> 5 - O usuário pode copiar o texto traduzido <br>

> Extensões: <br>
> 1a - O sistema mostra a tabela periódica atualizada <br>
> 1b -  O usuário pode verificar a massa do elemento clicando em seu respectivo na tabela periódica <br>
> 2a - O sistema verifica se o texto digitado está dentro do limite de caracteres <br>
> 2b - O sistema verifica se existem caracteres inválidos no texto digitado <br>
> 2c - O sistema verifica se o que digitado corresponde a um elemento químico <br>
> 5a - O usuário pode fazer o download do texto traduzido em arquivo .pdf <br>


