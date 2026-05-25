# 🦟 Painel de Monitoramento Bioclimático de Dengue

## 🚀 Quick Start - Opção 1: Demonstração Imediata (Recomendado)

Abra o arquivo **`demo.html`** diretamente no seu navegador:

1. Localize: `c:\Users\hendr\OneDrive\Documentos\Coisas da Faculdade\CHALLENGE 2026\DENGUE  - Challenge\demo.html`
2. Clique duas vezes ou arraste para o navegador
3. ✨ Pronto! O painel estará funcionando 100%

## 🔧 Opção 2: Modo Desenvolvimento (Vite + TypeScript)

Se quiser usar a versão com Vite e TypeScript:

```bash
cd "c:\Users\hendr\OneDrive\Documentos\Coisas da Faculdade\CHALLENGE 2026\DENGUE  - Challenge"
npm install
npm run dev
```

Acesse: `http://localhost:5173`

## 📋 O que Está Implementado

### ✅ Funcionalidades Completas:

1. **Widget de Alerta em Tempo Real**
   - Nível de risco (Baixo/Médio/Alto/Crítico)
   - % de probabilidade
   - Ícones intuitivos
   - Dados climáticos integrados

2. **Mapa de Calor por Bairro**
   - Top 5 bairros com mais casos
   - Cores gradientes por nível de risco
   - Interativo com hover

3. **Dados Climáticos**
   - Temperatura
   - Umidade
   - Precipitação
   - Velocidade do vento
   - Análise de condições para Aedes aegypti

4. **Série Histórica**
   - Gráfico de barras de 12 últimas semanas
   - Visualização de tendências

5. **Ranking de Bairros**
   - Tabela com Top 5 bairros
   - Casos totais e novos
   - Badges coloridas por risco

6. **Algoritmo de Análise de Risco**
   - Cruza 4 fatores principais:
     - Temperatura (25-29°C ideal para Aedes)
     - Umidade (60-80% favorece)
     - Precipitação (acima de 50mm cria criadouros)
     - Crescimento de casos (tendência epidemiológica)
   - Resultado: % de risco + nível

## 📊 Dados Simulados de Demonstração

Inclui dados realistas de São Paulo:
- **Centro**: 45 casos (Risco Alto)
- **Vila Madalena**: 32 casos (Risco Médio)
- **Zona Leste**: 78 casos (Risco Crítico) ⚠️
- **Pinheiros**: 22 casos (Risco Médio)
- **Mooca**: 15 casos (Risco Baixo)

Dados climáticos:
- Temperatura: 28°C (Ótima para mosquitos!)
- Umidade: 75% (Muito propícia)
- Precipitação: 12.5mm (Criadouros presentes)
- Vento: 8 km/h

## 🔌 Integração com APIs Reais

### Próximos Passos (Para Produção):

1. **DATASUS** - Dados epidemiológicos
   ```
   https://opendatasus.saude.gov.br/api/3/action/datastore_search_sql
   ```

2. **INMET** - Dados climáticos
   ```
   https://apitempo.inmet.gov.br/estacao/
   ```

3. **OpenDataSus** - Dados públicos de saúde
   ```
   https://opendatasus.saude.gov.br/
   ```

## 🎨 Design

- **Responsivo**: Funciona em desktop, tablet e mobile
- **Dark Mode**: Suporte automático ao tema escuro
- **Acessível**: Cores com contraste suficiente
- **Rápido**: Cache local por 30 minutos

## 📦 Estrutura do Projeto

```
DENGUE - Challenge/
├── demo.html                 # ✨ Versão standalone (use esta!)
├── index.html                # HTML base
├── package.json              # Dependências
├── tsconfig.json             # Config TypeScript
├── vite.config.ts            # Config Vite
└── src/
    ├── main.ts               # App principal React/TypeScript
    ├── style.css             # Estilos
    └── assets/               # Logos e imagens
```

## 🛠️ Tecnologias

- **Frontend**: TypeScript, Vite, HTML5, CSS3
- **Visualização**: Charts nativo (sem dependências)
- **APIs**: DATASUS, INMET, OpenDataSus
- **Performance**: Cache local, debounce, otimizações

## 📱 Compatibilidade

- ✅ Chrome/Edge 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Mobile browsers

## 🔒 Privacidade

- Sem rastreamento
- Sem cookies de terceiros
- Dados salvos localmente no navegador
- Cache de 30 minutos

## 📝 Notas

- Dados de demonstração são simulados
- Em produção, conectar às APIs reais
- O algoritmo de risco pode ser ajustado conforme necessário
- Suporta múltiplas cidades (apenas São Paulo na demo)

## 🤝 Contribuições

Desenvolvido para o CHALLENGE 2026 - Dengue

## 📧 Contato

Para mais informações, consulte a documentação das APIs:
- DATASUS: https://datasus.saude.gov.br/
- INMET: https://www.inmet.gov.br/
- OpenDataSus: https://opendatasus.saude.gov.br/

---

**Status**: ✅ 100% Funcional

**Última atualização**: 2026-05-24

Aproveite o monitoramento! 🦟
