
# Dashboard de Campanha Digital (Streamlit)

Pronto para publicação no **Streamlit Community Cloud**.

## 🚀 Como rodar localmente
```bash
# 1) Clonar ou baixar este projeto
# 2) (Opcional) Criar virtualenv
pip install -r requirements.txt
streamlit run app.py
```

O app abrirá em http://localhost:8501

## 📦 Estrutura
```
streamlit_campaign_dashboard/
├── app.py
├── requirements.txt
├── README.md
└── data/
    └── synthetic_campaign.csv
```

## 📤 Como publicar no Streamlit Cloud
1. Crie um repositório no GitHub e envie estes arquivos.
2. Acesse https://share.streamlit.io/ e conecte seu GitHub.
3. Selecione o repositório e o arquivo `app.py`. Pronto!

## 📄 Sobre o CSV
Você pode usar o dataset sintético em `data/synthetic_campaign.csv` ou enviar seu próprio CSV pelo app.
Colunas esperadas (nomes flexíveis): `date, city, platform, objective, budget, impressions, reach, clicks, leads, conversions`.
Se faltar `ctr`, `cpc` ou `cpl`, o app calcula automaticamente.
