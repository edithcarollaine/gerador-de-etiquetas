# Gerador de etiquetas com código de barras

API REST em Flask que recebe o código de um produto e gera a imagem de uma etiqueta com código de barras (padrão **Code128**), pronta para impressão em logística e controle de estoque.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)

<p align="center">
  <img src="123-456-789.png" alt="Etiqueta gerada para o código 123-456-789" width="320">
</p>

## Funcionalidades

- Gera etiquetas com código de barras **Code128** a partir de um código de produto
- Valida os dados recebidos e responde com **erro 422** quando o código vem vazio, faltando ou em formato errado
- Tratamento centralizado de erros, sempre com respostas em JSON
- Testes automatizados com **pytest**, incluindo testes com *mock*

## Arquitetura

O projeto começou como um script único ([`run_raw.py`](run_raw.py)) e foi reorganizado em camadas, cada uma com uma responsabilidade:

```
src/
├── main/          # servidor Flask e rotas
├── validators/    # validação do corpo da requisição (Cerberus)
├── views/         # monta a resposta HTTP
├── controlles/    # regra de negócio
├── drivers/       # geração do código de barras (python-barcode)
└── errors/        # tipos de erro e tratamento centralizado
```

Separar as camadas deixa cada parte testável sozinha: o controller, por exemplo, é testado sem gerar nenhuma imagem de verdade.

## Como usar

### Instalação

```bash
git clone https://github.com/edithcarollaine/gerador-de-etiquetas.git
cd gerador-de-etiquetas
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
```

### Rodando a API

```bash
python run.py
```

A API sobe em `http://127.0.0.1:5000`.

### Gerando uma etiqueta

**Requisição**

```http
POST /create_tag
Content-Type: application/json

{ "product_code": "123-456-789" }
```

**Resposta (200)**

```json
{
  "data": {
    "type": "Tag Image",
    "count": 1,
    "path": "123-456-789.png"
  }
}
```

**Resposta com erro (422)**, quando o código não é texto:

```json
{
  "errors": [
    { "title": "UnprocessableEntity", "detail": { "product_code": ["must be of string type"] } }
  ]
}
```

### Rodando os testes

```bash
pytest
```

## Tecnologias

Python · Flask · Cerberus · python-barcode · Pillow · pytest

## Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).
