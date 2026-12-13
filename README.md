# 🎀 Automação de Cadastro de Produtos ₊˚⊹♡

<div align="center">

🤖 Projeto prático de automação de processos em **Python** utilizando **PyAutoGUI** e **Pandas** para leitura de dados em CSV e cadastro automático de produtos em um sistema web.

<br>

[![Online Resume](https://img.shields.io/badge/Online_Resume-FF69B4?style=for-the-badge&logo=read-the-docs&logoColor=white)](https://dannsouz.github.io/My-Resume/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-DDA0DD?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/danna-souza/)
[![GitHub Profile](https://img.shields.io/badge/GitHub_Profile-FF8FAB?style=for-the-badge&logo=github&logoColor=white)](https://github.com/DannSouz)

</div>

---

## 🎥 Demonstração

<div align="center">
  <img src="./assets/demo.gif" alt="Demonstração da automação de cadastro de produtos" width="100%">
</div>

---

## 🌸 Sobre o projeto

Desenvolvido durante meus estudos em Python e Engenharia de Software, este projeto automatiza uma rotina repetitiva de cadastro de produtos, fortalecendo minha base técnica em scripts e automação como complemento à minha atuação em **Quality Assurance (QA)**.

> 🧪 Para projetos focados em Testes de Software, veja também o meu **[QA Portfolio](https://github.com/DannSouz/QA-portfolio)**.

### ⚙️ Como a automação funciona

1. **Abertura do navegador:** inicia o Google Chrome e acessa o sistema web de cadastro.
2. **Login automático:** preenche as credenciais e acessa o formulário de produtos.
3. **Leitura da base de dados:** importa os registros de [`produtos.csv`](./assets/produtos.csv) com **Pandas** (`codigo`, `marca`, `tipo`, `categoria`, `preco_unitario`, `custo` e `obs`).
4. **Preenchimento e envio:** insere cada campo via **PyAutoGUI**, tratando o campo opcional `obs` quando vazio (`nan`).
5. **Repetição controlada:** rola a página ao topo e repete o processo até finalizar todos os itens da planilha.

---

## 🗂️ Estrutura do repositório

- [`assets/Jornada.py`](./assets/Jornada.py) — Script principal da automação
- [`assets/produtos.csv`](./assets/produtos.csv) — Base de dados de produtos utilizada no cadastro
- [`assets/demo.gif`](./assets/demo.gif) — Demonstração em vídeo da execução

---

## 🛠️ Tecnologias

<div align="center">

![Python](https://img.shields.io/badge/Python-FF69B4?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-FF8FAB?style=for-the-badge&logo=pandas&logoColor=white)
![PyAutoGUI](https://img.shields.io/badge/PyAutoGUI-DDA0DD?style=for-the-badge&logo=python&logoColor=white)

</div>

---

## ▶️ Como executar

1. Instale as dependências:
   ```bash
   pip install pyautogui pandas
   ```
2. Acesse a pasta `assets` (para que o script encontre o `produtos.csv` no mesmo diretório) e execute:
   ```bash
   cd assets
   python Jornada.py
   ```

> **Observações:**
> - As coordenadas de clique (`x`, `y`) em `Jornada.py` podem precisar de ajuste conforme a resolução do seu monitor.
> - Para interromper a execução a qualquer momento, mova o cursor do mouse para o **canto superior esquerdo** da tela (*fail-safe* do PyAutoGUI).

---

<div align="center">

˚₊‧꒰ა 🎀 ໒꒱ ‧₊˚

**automatizando • aprendendo • evoluindo**

🐍 um script de cada vez ♡

</div>
