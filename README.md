# Sistema de Solicitação de Cancelamento (Automação com Google Apps Script)

Desenvolvi um sistema completo para automatizar o processo de solicitações de cancelamento, integrando formulário web, envio de e-mails e controle operacional em planilhas.

O objetivo foi eliminar processos manuais, reduzir erros operacionais e criar um fluxo estruturado e rastreável.

---

## 💡 Visão geral

Este sistema permite que qualquer usuário preencha um formulário online e, automaticamente:

- Registre os dados em uma base estruturada
- Dispare um e-mail completo com todas as informações
- Inicie um fluxo de acompanhamento operacional
- Organize dados financeiros e logísticos
- Gere controle de devolução de materiais e kits

---

## ⚙️ Tecnologias utilizadas

- Google Apps Script
- JavaScript (frontend e backend)
- HTML e CSS
- Google Sheets (como banco de dados)
- Gmail (automação de envio de e-mails)

---

## 🚀 Principais funcionalidades

### 🔹 Formulário inteligente
- Interface dinâmica e responsiva
- Campos condicionais (ex: cursos extras, devolução de materiais)
- Controle por segmento e unidade
- Upload de arquivos (termo de cancelamento)

---

### 🔹 Automação de dados
- Registro automático em planilha de solicitações
- Criação automática de linha na planilha de acompanhamento
- Padronização de dados para análise futura

---

### 🔹 Fluxo operacional
- Controle de etapas do processo
- Status automático (Pendente, Em andamento, Concluído)
- Integração entre áreas (financeiro, acadêmico, sistemas)

---

### 🔹 Gestão de materiais e kits
- Kits definidos por segmento
- Quantidade de volumes pré-configurada
- Entrada de valor pago e quantidade recebida
- Materiais com valores editáveis e cálculo automático

---

### 🔹 Cálculo automático
- Total de kits
- Total de materiais devolvidos
- Total geral do processo

---

### 🔹 E-mail automatizado (nível premium)
- Template estruturado em blocos
- Separação por seções (acadêmico, financeiro, devolução, etc.)
- Destaque visual para dados importantes
- Nome do solicitante e e-mail incluídos
- `reply-to` configurado para resposta direta ao solicitante
- Anexo automático do documento enviado

---

### 🔹 Experiência do usuário
- Feedback visual durante envio
- Tela de sucesso personalizada
- Redirecionamento para novo envio sem quebra de sessão

---

## 🔄 Fluxo do sistema

1. Usuário acessa o formulário
2. Preenche os dados
3. Anexa o documento
4. Envia a solicitação
5. Sistema:
   - Registra nas planilhas
   - Dispara e-mail automaticamente
   - Inicia o fluxo de acompanhamento
6. Usuário recebe confirmação visual

---

## 📊 Impacto do projeto

- Redução de trabalho manual
- Padronização de processos
- Maior controle e rastreabilidade
- Integração entre áreas
- Diminuição de erros operacionais
- Melhoria na experiência do usuário interno

---

## 🧠 Conceitos aplicados

- Automação de processos
- Integração de sistemas (low-code)
- Estruturação de dados
- UX aplicada a formulários
- Organização de fluxo operacional
- Manipulação de DOM e eventos
- Tratamento de arquivos (Base64)
- Templates dinâmicos

---

## 🏁 Conclusão

Este projeto demonstra como é possível transformar um processo manual em um fluxo automatizado, escalável e organizado utilizando apenas ferramentas nativas do Google.

É um exemplo prático de como tecnologia pode gerar impacto direto na operação e na eficiência de um negócio.

---

## 🔥 Destaque técnico

- Sistema 100% funcional sem backend externo
- Execução server-side via Apps Script
- Integração direta com Google Sheets e Gmail
- Interface dinâmica com lógica condicional avançada

---

💻 Projeto desenvolvido com foco em eficiência, organização e impacto real no negócio.


