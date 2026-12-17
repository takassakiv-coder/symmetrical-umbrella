# Calculadora em Python

Calculadora de terminal em Python com 9 operações, validação de entrada e tratamento de erros.

## Funcionalidades

- Soma, subtração, multiplicação e divisão
- Divisão inteira e resto da divisão
- Potência e raiz quadrada
- Porcentagem (calcula `b%` de `a`)
- Aceita vírgula ou ponto nos números (ex.: `2,5` ou `2.5`)
- Pede o número de novo se o usuário digitar um valor inválido
- Trata erros como divisão por zero e raiz quadrada de número negativo
- Menu que se repete até o usuário escolher sair

## Como rodar

É necessário ter o [Python 3](https://www.python.org/downloads/) instalado.

```bash
python calculadora.py
```

## Exemplo de uso

```
===== CALCULADORA =====
1  - Soma (+)
2  - Subtração (-)
3  - Multiplicação (*)
4  - Divisão (/)
5  - Divisão inteira (//)
6  - Resto da divisão (%)
7  - Potência (^)
8  - Raiz quadrada (√)
9  - Porcentagem
0  - Sair
Escolha uma opção: 4
Digite o primeiro número: 10
Digite o segundo número: 0
Erro: Não é possível dividir por zero.
```

## Tecnologias

- Python 3 (apenas biblioteca padrão, módulo `math`)

## Estrutura do código

- Uma função para cada operação (`somar`, `subtrair`, `dividir`, etc.)
- `ler_numero`: valida a entrada do usuário
- `mostrar_menu` e `main`: interface e laço principal do programa
- Dicionário de operações para evitar uma sequência longa de `if/elif`

## Próximos passos

- [ ] Separar as funções de cálculo (`operacoes.py`) da interface (`main.py`)
- [ ] Adicionar testes automatizados com `pytest`
- [ ] Adicionar histórico de operações

## Autor

**Vinycius Yudi da Maia Takassaki**
[LinkedIn](https://linkedin.com/in/vinycius-takassaki-b8a258347)
