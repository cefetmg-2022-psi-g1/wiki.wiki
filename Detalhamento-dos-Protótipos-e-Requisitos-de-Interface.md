# Interface de usuário [Principal]

## Leiaute sugerido
> Esboço da interface [Principal]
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

# Interface de usuário [Documentação - Mostra de elementos químicos]

## Leiaute sugerido
> Esboço da interface [Documentação - Mostra de elementos químicos]
![image](https://user-images.githubusercontent.com/70491757/168579612-c84d5b20-7a48-4048-8444-b335184bd8e6.png)

## Campos
|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|			
|1| Busca | Recebe um elemento químico a ser buscado | Caracteres alfanuméricos | Texto | 20 caracteres |

## Comandos
|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
|1| Mostrar todos elementos químicos | Mostra em Braille a representação do elemento químico | Não se aplica |

# Interface de usuário [Sobre o projeto]

## Leiaute sugerido
> Esboço da interface [Sobre o projeto]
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
			


