# Interface de usuário INT01 [Principal]

## Leiaute sugerido
> Esboço da interface INT01 [Principal]
![image](https://user-images.githubusercontent.com/70491757/168577350-985ce626-4157-4506-87d3-66e16f625229.png)
> Esboço da interface [Principal com teclado]
![image](https://user-images.githubusercontent.com/70491757/168578259-ec5fd1fb-0a0f-454f-adb8-4876aa393d57.png)
> Esboço da interface [Principal com o menu aberto]
![image](https://user-images.githubusercontent.com/70491757/168578370-304179de-3ad0-47ab-a1df-f7038cf18c3d.png)

## Campos
|#| Nome	| Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|			
|1| Caixa de entrada | Recebe o texto a ser traduzido | Caracteres da tabela ASCII | Texto | 10⁶ caracteres |
|2| Caixa de saída | Mostra a saída do texto traduzido | Caracteres da tabela ASCII | Texto | Apenas texto Braille |
|3| Entrada de arquivos | Recebe arquivos a serem traduzidos | Arquivos tipo texto | Arquivo | .pdf, .txt, .docx |

## Comandos
|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
|1| Traduzir | Converte o texto do campo input para Braille e mostra no output | Apenas disponível se houver texto na entrada |		
|2| Output arquivos | Output que baixa arquivo com o texto traduzido | Apenas disponível se houver texto na saída |
|3| Ajustar contraste | Comando que mostra o menu com informações sobre o site, ajuda e fale conosco | Não se aplica |
|4| Visualizar menu | Comando que mostra o menu com informações sobre o site, ajuda e fale conosco | Não se aplica |

# Interface de usuário INT02 [Documentação - Mostra de elementos químicos]

## Leiaute sugerido
> Esboço da interface INT02 [Documentação - Mostra de elementos químicos]
![image](https://user-images.githubusercontent.com/70491757/168579612-c84d5b20-7a48-4048-8444-b335184bd8e6.png)

## Campos
|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|			
|1| Busca | Recebe um elemento químico a ser buscado | Caracteres alfanuméricos | Texto | 20 caracteres |

## Comandos
|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
|1| Mostrar todos elementos químicos | Mostra em Braille a representação do elemento químico | Não se aplica |

# Interface de usuário INT03 [Sobre o projeto]

## Leiaute sugerido
> Esboço da interface INT03 [Sobre o projeto]
![image](https://user-images.githubusercontent.com/70491757/173204717-5c9d2b46-466b-4f6d-9c20-bd5877272dff.png)

## Campos
|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|			
|1| Fale conosco | Permite que o usuário fale com os desenvolvedores | Caracteres alfanuméricos | Texto | 300 caracteres |

## Comandos
|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
|1| Quem somos nós? | Mostra os desenvolvedores da aplicação | Não se aplica |	
|2| Ajuda | Mostra um tutorial sobre a página | Não se aplica |	

# Interface de usuário INT04 [Login e cadastro]

## Leiaute sugerido
> Esboço da interface INT04 [Login e cadastro]
![image](https://user-images.githubusercontent.com/70491757/173204784-786737d4-3cc2-431c-a596-31370970341e.png)

## Campos
|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|			
|1| E-mail (Login) | Inserção do e-mail utilizado para fazer login | Formato de e-mail | Texto | 400 caracteres |
|2| Senha (Login) | Inserção da senha utilizada para fazer login | Caracteres alfanuméricos | Texto | 100 caracteres |
|3| E-mail (Cadastro) | Inserção do e-mail para realização do cadastro | Formato de e-mail | Texto | 400 caracteres |
|4| Nome de usuário (Cadastro) | Inserção do nome de usuário para realização do cadastro | Caracteres alfanuméricos | Texto | 50 caracteres |
|5| Senha (Cadastro) | Inserção da senha para realização do cadastro | Caracteres alfanuméricos | Texto | 100 caracteres |
|6| Confirmar senha (Cadastro) | Confirmação da senha inserida anteriormente | Mesmo texto inserido no campo anterior. | Texto | 100 caracteres |

## Comandos
|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
|1| Efetuar login | O sistema checa as informações no banco de dados e efetua o login do usuário | O usuário deve ter cadastro no sistema |	
|2| Cadastrar | O sistema efetua o cadastro do usuário | Não se aplica |			

# Interface de usuário INT05 [Histórico do usuário]

## Leiaute sugerido
> Esboço da interface INT05 [Histórico do usuário]
![image](https://user-images.githubusercontent.com/70491757/173205167-39143d4b-9bd8-4acc-9b6b-f3d1d63aa1d0.png)

## Campos
|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|			
|1| | | | | |

## Comandos
|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
|1| | | |	


