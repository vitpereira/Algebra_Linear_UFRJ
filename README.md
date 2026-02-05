# Álgebra Linear - IE/UFRJ

Slides das aulas de Álgebra Linear do Instituto de Economia da UFRJ em formato LaTeX/Beamer.

## Estrutura do Repositório

```
├── preamble.tex       # Configurações compartilhadas do Beamer
├── main.tex           # Documento principal com índice do curso
└── aulas/             # Slides individuais de cada aula
    ├── aula01_introducao.tex
    ├── aula02_revisao.tex
    ├── ...
    └── aula18_quadraticas_parte2.tex
```

## Conteúdo do Curso

1. **Introdução e Revisão** (Aulas 1-2)
2. **Geometria em R²/R³/Rⁿ** (Aulas 3-4)
3. **Matrizes e Sistemas Lineares** (Aulas 5-8)
4. **Espaços Vetoriais** (Aulas 9-10)
5. **Transformações Lineares** (Aulas 11-13)
6. **Produto Interno** (Aulas 14-16)
7. **Formas Quadráticas** (Aulas 17-18)

## Como Compilar

### Usando Overleaf
1. Faça upload do repositório para o Overleaf
2. Compile `main.tex` para a visão geral ou os arquivos individuais em `aulas/`

### Localmente
```bash
cd aulas
pdflatex aula01_introducao.tex
```

Requer uma distribuição LaTeX (TeX Live, MiKTeX) com o pacote `beamer` instalado.

## Licença

Material didático para uso acadêmico.
