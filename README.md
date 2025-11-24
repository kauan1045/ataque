# 🔐 Framework Educacional para Simulação de Ataques de Força Bruta  
**Uso permitido somente em ambientes autorizados e controlados.**

Este projeto é 100% educacional e criado para fins de estudo sobre segurança da informação, auditorias internas e testes de robustez em sistemas **com autorização explícita**.

O Framework permite **simular** como ataques de força bruta funcionam, para que equipes de segurança possam entender riscos, defender melhor seus sistemas e treinar modelos de mitigação.

---

## ⚠ AVISO LEGAL (LEIA ANTES DE USAR)

Este projeto é destinado **EXCLUSIVAMENTE** para:

- Laboratórios locais  
- Plataformas de testes próprias  
- CTFs  
- Ambientes corporativos com autorização formal  
- Estudos acadêmicos  
- Demonstrações controladas  

❌ **É ESTRITAMENTE PROIBIDO** utilizar este framework contra sistemas de terceiros sem permissão.  
❌ Isso é crime (Lei 12.737/2012 – Carolina Dieckmann).  
✔ O objetivo é **defesa e ensino**, nunca ataque.

---

## 📚 Sumário
- [Sobre o Projeto](#sobre-o-projeto)
- [Como Um Ataque de Força Bruta Funciona](#como-um-ataque-de-força-bruta-funciona)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Wordlists](#wordlists)
- [Scripts](#scripts)
- [Configurações](#configurações)
- [Como Usar de Forma Segura](#como-usar-de-forma-segura)
- [Boas Práticas de Segurança](#boas-práticas-de-segurança)
- [Licença](#licença)

---

## 📖 Sobre o Projeto

Este projeto simula o comportamento de mecanismos de força bruta para:

- entender como atacantes podem tentar adivinhar senhas,
- testar a robustez de sistemas internos,
- medir taxa de falhas,
- treinar defesas como:
  - rate limiting  
  - lockout temporário  
  - análise comportamental  
  - captchas  
  - MFA  

Ele **não realiza ataques reais contra outros sites**, apenas simula processos e analisa respostas.

---

## 🔍 Como Um Ataque de Força Bruta Funciona

Um ataque de força bruta é um método onde um atacante tenta descobrir uma senha ou chave tentando **todas as combinações possíveis** ou usando **listas de senhas conhecidas**.

Etapas conceituais:

1. **Coleta de Informações**  
   Identificar login, endpoint ou campo a ser testado (somente autorizado).

2. **Geração/Leitura de Wordlist**  
   Arquivo contendo possíveis senhas ou combinações.

3. **Envio de Requisições**  
   Cada senha é testada individualmente.

4. **Análise da Resposta**  
   O sistema responde com:
   - sucesso  
   - falha  
   - bloqueio temporário  
   - captcha  
   - timeout  

5. **Registro dos resultados**  
   Usado para análise forense e melhoria de defesas.

Este framework **simula** essas etapas apenas em ambientes controlados.

---

## 📂 Estrutura do Projeto

