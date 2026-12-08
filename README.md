# 🎯 Geradores de Loteria

**Monte combinações, personalize seus jogos e explore estatísticas históricas em uma experiência simples e responsiva.**

O **Geradores de Loteria** é um aplicativo web independente para ajudar você a montar combinações para Mega-Sena, Mega da Virada, Dupla Sena e Lotofácil. Escolha a modalidade, ajuste os números e gere seus jogos sem precisar criar uma conta.

<p align="center">
  <a href="https://github.com/emerson2026git/loterica">
    <strong>⭐ Conheça o projeto no GitHub</strong>
  </a>
</p>

> **Aviso:** este aplicativo é uma ferramenta independente para gerar combinações. Não é um canal de apostas, não realiza pagamentos e não possui vínculo oficial com a CAIXA.

---

## ✨ Funcionalidades

- 🎯 **Quatro modalidades:** Mega-Sena, Mega da Virada, Dupla Sena e Lotofácil.
- 🎲 **Geração aleatória:** utiliza a Web Crypto API do navegador (`crypto.getRandomValues`).
- 📊 **Frequência 10 anos:** modo alternativo que pondera a seleção com base em frequências históricas.
- 🎮 **Volante interativo:** selecione dezenas para fixar ou excluir.
- 🔢 **Múltiplos jogos:** gere 1, 3 ou 5 combinações por operação.
- 📈 **Estatísticas:** consulte dezenas mais e menos frequentes e a frequência individual.
- 📋 **Copiar e compartilhar:** facilite o envio das combinações.
- 📝 **Histórico local:** consulte jogos gerados e preferências salvas no navegador.
- 🌙 **Tema visual:** claro, escuro ou automático.
- 🤝 **Bolão da Mega-Sena:** controles de participantes/cotas e apostas disponíveis no modo correspondente.

## 🚀 Como utilizar

1. Abra o aplicativo.
2. Escolha a modalidade desejada.
3. Configure a quantidade de dezenas e jogos.
4. Opcionalmente, fixe ou exclua números no volante.
5. Selecione **Aleatório** ou **Frequência 10 anos**.
6. Gere, confira, copie ou compartilhe suas combinações.

## 📊 Como funciona a frequência histórica?

O modo **Frequência 10 anos** considera dados históricos para ponderar a seleção das dezenas. Ele oferece uma maneira diferente de explorar os dados e personalizar a geração.

**Frequência passada não prevê sorteios futuros.** Os concursos são independentes, e esse recurso não aumenta as probabilidades matemáticas de premiação. Todas as combinações válidas continuam sujeitas às regras e probabilidades da modalidade.

## 📱 Acesso e instalação

O projeto utiliza tecnologias web e possui configuração de Manifest e Service Worker para uma experiência PWA em ambientes compatíveis.

- Interface responsiva para computadores e dispositivos móveis.
- Preferências e histórico mantidos no armazenamento local do navegador.
- O funcionamento instalável/offline depende de publicação HTTPS e da disponibilidade dos recursos necessários.

### Executar localmente

**Baixar ZIP:** no GitHub, clique em **Code → Download ZIP**, extraia o projeto e abra `loterica.html` em um navegador atualizado.

**Ou clonar via Git:**

```bash
git clone https://github.com/emerson2026git/loterica.git
cd loterica
```

Em seguida, abra `loterica.html` ou utilize um servidor HTTP local.

## 🛠️ Tecnologias

- HTML5
- CSS3
- JavaScript
- Web Crypto API
- LocalStorage
- Web App Manifest
- Service Worker
- Google Fonts

## 🔐 Privacidade

- Não é necessário criar uma conta para usar as funções locais.
- Preferências e histórico são armazenados no navegador.
- O aplicativo não realiza apostas nem transações financeiras.

## ⚠️ Jogue com responsabilidade

Este software é uma ferramenta de entretenimento e apoio à montagem de combinações. Não oferece previsões, garantias de premiação ou aumento das chances de acerto. Aposte somente pelos canais oficiais e respeite os limites legais e financeiros.

## 🤝 Contribuições

Encontrou um erro ou tem uma ideia?

- Abra uma **Issue** com a descrição do problema ou sugestão.
- Envie uma **Pull Request** com melhorias.
- Ao relatar um erro, informe navegador, dispositivo e passos para reproduzi-lo.

Se o projeto foi útil, deixe uma ⭐ no repositório e compartilhe!

## 👨‍💻 Autor

**Emerson S Ferreira**

Projeto independente. Mega-Sena, Dupla Sena, Lotofácil e demais marcas citadas pertencem aos respectivos titulares. Consulte os canais oficiais para regras e informações atualizadas.
