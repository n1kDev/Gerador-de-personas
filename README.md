# Gerador de Personas

Aplicação web que ajuda empresas a criar **personas estratégicas** a partir de um questionário guiado. Ao final, o sistema gera automaticamente um **cartão de persona** e um **infográfico em formato de mapa da empatia**, prontos para imprimir ou exportar em PDF.

Projeto acadêmico desenvolvido em equipe. **Liderança técnica e lógica em JavaScript: [Nicolas Vieira de Lima](https://www.linkedin.com/in/nicolas-v1eira).**

## Como funciona

1. **Cadastro do projeto:** o usuário informa nome, e-mail, nome do projeto e categoria, com validação dos campos.
2. **Perfil da persona:** formulário em 3 etapas com barra de progresso (descrição, empresa, status, faixa etária, funções, estado civil, gênero e salário). Em seguida, escolhe um avatar em um carrossel.
3. **Mapa da empatia:** perguntas geradas dinamicamente em cards. Cada card abre um pop-up com:
   - campo para a resposta;
   - vídeo explicativo da pergunta;
   - dica com exemplo pronto, que pode ser aceita para preencher a resposta automaticamente.
4. **Resultado:** o usuário escolhe entre o **cartão da persona** e o **infográfico**, montados com todas as respostas, e pode imprimir ou salvar em PDF.

Perguntas do mapa da empatia: *O que vê? · O que escuta? · O que fala e faz? · O que pensa e sente? · Quais são suas dores? · Quais são seus ganhos?*

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Interface | HTML5, CSS3 (estilos organizados por página) |
| Lógica | JavaScript puro com ES Modules |
| Dados entre páginas | `localStorage` com objetos JSON |
| Ícones | Font Awesome |

## Destaques técnicos

- **Formulário em etapas reutilizável:** uma única função configura cada etapa a partir de um mapa de campos, valida os dados e libera o botão de avançar só quando tudo está preenchido.
- **Estado persistido entre páginas:** cada etapa é salva no `localStorage` e mesclada em um objeto único (`dadosCompletos`), usado para montar o resultado final.
- **Cards gerados dinamicamente:** as perguntas e dicas ficam em módulos de dados (`model/`), e a interface é renderizada a partir deles. Para adicionar uma pergunta, basta editar o modelo.
- **Exportação:** o resultado tem folha de estilo de impressão própria, para gerar PDF direto do navegador.

## Estrutura

```
index.html             # cadastro do projeto
cadastroPersona.html   # perfil da persona em etapas + escolha de avatar
perguntas.html         # mapa da empatia em cards
escolherFinal.html     # escolha do formato final
final.html             # infográfico
final2.html            # cartão da persona
model/                 # perguntas e dicas (dados)
js/
  script.js            # lógica do formulário em etapas
  automacoes/          # geração dos cards e pop-ups
  acoes/               # botões de dica, avançar e imprimir
  Passar dados/        # leitura e gravação no localStorage
css/                   # estilos por página
img/                   # avatares e elementos visuais
```

## Como rodar

Não precisa instalar nada.

1. Clone o repositório:
   ```bash
   git clone https://github.com/n1kDev/Gerador-de-personas.git
   ```
2. Abra a pasta no VS Code e inicie o **Live Server** no arquivo `index.html`.

O Live Server (ou outro servidor local) é necessário porque o projeto usa ES Modules, que não carregam abrindo o arquivo direto pelo navegador.

## Próximos passos

- Completar as dicas e vídeos de todas as perguntas.
- Salvar as personas em um back-end com banco de dados, em vez do `localStorage`.
- Permitir compartilhar a persona por link.