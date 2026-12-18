# IMOGO

App Streamlit de copywriter imobiliário com IA. A partir de dados do imóvel e fotos enviadas pelo usuário, gera textos de anúncio para redes sociais, com recorte de imagens. Inclui cadastro/login, planos grátis e PRO e histórico de anúncios gerados.

## Stack

- Python · Streamlit
- MongoDB (PyMongo) para usuários e histórico
- openai (modelo de IA via GitHub Models) para geração dos textos
- Pillow (tratamento/recorte de imagens) · bcrypt (senhas) · python-dotenv

## Como rodar

```bash
pip install -r requirements.txt
streamlit run app.py
```

É necessário configurar os secrets do Streamlit usados pelo `app.py` (conexão com o MongoDB e token de acesso ao modelo de IA).
