# Automated Legal Petition Generation from Client Documents

🤖 Automação completa para geração de petições legais a partir de documentos de clientes usando IA (Google Gemini).

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Características](#características)
- [Pré-requisitos](#pré-requisitos)
- [Instalação](#instalação)
- [Configuração](#configuração)
- [Como Usar](#como-usar)
- [Estrutura do Workflow](#estrutura-do-workflow)
- [Variáveis e Placeholders](#variáveis-e-placeholders)
- [Campos Extraídos](#campos-extraídos)
- [Suporte](#suporte)
- [Licença](#licença)

## 🎯 Visão Geral

Este projeto automatiza o processo de geração de petições legais a partir de documentos de clientes em PDF. O workflow:

1. ✅ Monitora uma pasta no Google Drive
2. 📥 Baixa automaticamente novos arquivos PDF
3. 📄 Extrai informações estruturadas do documento
4. 🤖 Utiliza IA (Google Gemini) para gerar petições profissionais
5. 📋 Preenche um template do Google Docs com os dados
6. 💾 Salva a petição final no Google Drive

## ✨ Características

- **Automação Completa**: Reduz o trabalho manual em até 80%
- **Extração Inteligente**: Utiliza IA para extrair dados do PDF
- **Geração de Petições**: Cria petições estruturadas e juridicamente adequadas
- **Suporte Bilíngue**: Campos em português (casos trabalhistas brasileiros)
- **Escalável**: Processa múltiplos documentos continuamente
- **Rastreável**: Cada petição inclui data de geração e identificação

## 📦 Pré-requisitos

Você precisará de:

- ✅ Conta no **n8n** (versão 1.0+)
- ✅ Conta Google com acesso a:
  - Google Drive (para monitorar pasta e salvar documentos)
  - Google Gemini API (para geração de texto com IA)
  - Google Docs (para criar e editar petições)
- ✅ Credenciais OAuth2 configuradas
- ✅ Template do Google Docs preparado (com placeholders)

## 🚀 Instalação

### 1. Prepare o Template do Google Docs

Crie um documento no Google Docs com os seguintes placeholders:

```
{{NOME_CLIENTE}}
{{CPF}}
{{RG}}
{{ENDERECO}}
{{NB}}
{{ESPECIE_REQUERIDA}}
{{ENTRADA_REQUERIMENTO}}
{{DATA_PERICIA}}
{{MOTIVO_PERICIA}}
{{PROFISSAO}}
{{DATA_ATENDIMENTO}}
{{DATA_ACIDENTE}}
{{CONTEXTO_ACIDENTE}}
{{PERIODO_RECUPERACAO}}
{{TEXTO_FATOS}}
{{TEXTO_FUNDAMENTACAO}}
{{REABILITACAO}}
{{NOME_DOUTOR}}
{{CRM}}
{{DATA_LAUDO}}
{{CONCLUSAO_MEDICA}}
{{TEXTO_PEDIDOS}}
{{DATA_GERACAO}}
```

Copie o ID da URL: `https://docs.google.com/document/d/**SEU_ID_AQUI**/edit`

### 2. Configure no n8n

1. Acesse sua instância do n8n
2. Clique em "+" para criar um novo workflow
3. Clique em "Import from file" ou "Import from URL"
4. Selecione o arquivo `Automated_Petition_Generation_from_Client_Documents.json`

## ⚙️ Configuração

### Passo 1: Adicione Credenciais do Google Drive

1. No n8n, vá para **Credentials**
2. Crie uma nova credencial: **Google Drive OAuth2 API**
3. Autorize o acesso à sua conta Google
4. Copie o ID da credencial

### Passo 2: Adicione Credenciais do Google Gemini

1. No n8n, vá para **Credentials**
2. Crie uma nova credencial: **Google Gemini API**
3. Adicione sua chave de API do Gemini
4. Copie o ID da credencial

### Passo 3: Adicione Credenciais do Google Docs

1. No n8n, vá para **Credentials**
2. Crie uma nova credencial: **Google Docs OAuth2 API**
3. Autorize o acesso à sua conta Google
4. Copie o ID da credencial

### Passo 4: Substitua os Placeholders

No workflow importado, substitua:

| Placeholder | Onde Encontrar | Como Substituir |
|---|---|---|
| `YOUR_GOOGLE_DRIVE_FOLDER_ID_HERE` | Pasta no Drive | Edite o node "Google Drive Trigger" |
| `YOUR_GOOGLE_DRIVE_CREDENTIAL_ID` | Credentials | Selecione a credencial na dropdown |
| `YOUR_GOOGLE_GEMINI_CREDENTIAL_ID` | Credentials | Selecione a credencial na dropdown |
| `YOUR_GOOGLE_DOCS_CREDENTIAL_ID` | Credentials | Selecione a credencial na dropdown |
| `YOUR_GOOGLE_DOCS_TEMPLATE_ID` | Template criado | Edite os nodes que fazem Get/Copy de documento |

## 📖 Como Usar

### Fluxo de Uso

1. **Salve o PDF na Pasta do Google Drive**
   - A pasta é monitorada automaticamente a cada minuto
   - O PDF deve conter informações estruturadas do cliente

2. **O Workflow Executa Automaticamente**
   - Detecta o novo arquivo
   - Extrai dados do PDF
   - Gera petição com IA
   - Cria e preenche o documento

3. **Acesse a Petição Gerada**
   - Um novo Google Docs é criado
   - Nome: "Petição - [data-hora]"
   - Localizado na mesma pasta do Drive

### Formato Esperado do PDF

O PDF deve conter as seguintes informações (pode estar em qualquer formato):

```
Nome Completo do Cliente: [Nome]
CPF: [###.###.###-##]
RG: [#########]
Endereço: [Rua, Número - Cidade]
Número do Benefício: [Número]
Espécie Requerida: [Tipo]
Data de Entrada do Requerimento: [DD/MM/YYYY]
Data da Perícia: [DD/MM/YYYY]
Motivo da Perícia: [Descrição]
Profissão: [Profissão]
Data do Atendimento: [DD/MM/YYYY]
Médico Responsável: [Nome]
CRM: [Número]
Data do Acidente: [DD/MM/YYYY]
Contexto do Acidente: [Descrição]
Período de Recuperação: [Período]
Conclusão Médica: [Descrição]
```

## 🔄 Estrutura do Workflow

```
Google Drive Trigger
        ↓
   Download File
        ↓
  Extract from File (PDF)
        ↓
Information Extractor (IA)
        ↓
  Get Template Docs
        ↓
  AI Agent (Gera Petição)
        ↓
Code in JavaScript (Processa Resposta)
        ↓
   Copy File (Cria Cópia)
        ↓
Update Document (Preenche Placeholders)
```

### Nodes Principais

| Node | Função |
|------|--------|
| **Google Drive Trigger** | Monitora pasta e detecta novos arquivos |
| **Download File** | Baixa o PDF detectado |
| **Extract from File** | Extrai texto do PDF |
| **Information Extractor** | Usa IA para extrair dados estruturados |
| **Google Gemini Chat Model** | Modelo de IA para processamento |
| **Create Petition Prompt** | Define o prompt para gerar petição |
| **AI Agent** | Agente de IA que gera a petição |
| **Code in JavaScript** | Processa e estrutura a resposta da IA |
| **Copy File** | Cria cópia do template |
| **Update Document** | Preenche o documento com dados |

## 📋 Variáveis e Placeholders

### Variáveis de Entrada (Do PDF)

```javascript
nome                    // Nome completo do cliente
cpf                     // CPF do cliente
rg                      // RG do cliente
endereco                // Endereço completo com CEP
nb                      // Número do Benefício
especie requerida       // Tipo de espécie requerida
entrada do requerimento // Data da entrada
data da pericia         // Data da perícia médica
motivo da pericia       // Motivo da perícia
profissao               // Profissão do paciente
data do atendimento     // Data do atendimento médico
medico responsavel      // Nome do médico
crm                     // CRM do médico
data do acidente        // Data do acidente de trabalho
contexto acidente       // Relato do acidente
periodo de recuperacao  // Período de recuperação
conclusao medica        // Conclusão médica
```

### Variáveis de Saída (Na Petição)

```javascript
prel1_1                 // Preâmbulo 1.1
prel1_2                 // Preâmbulo 1.2
prel1_3                 // Preâmbulo 1.3
ementa                  // Ementa da petição
texto_fatos             // Texto dos fatos
texto_fundamentacao     // Fundamentação jurídica
texto_reabilitacao      // Plano de reabilitação
texto_pedidos           // Pedidos específicos
```

## 🛠️ Campos Extraídos

O sistema extrai automaticamente os seguintes campos do PDF:

### Dados do Cliente
- Nome Completo
- CPF
- RG
- Endereço Completo com CEP

### Dados Processuais
- Número do Benefício (NB)
- Espécie Requerida
- Data da Entrada do Requerimento

### Dados Médicos
- Data da Perícia
- Motivo da Perícia
- Data do Atendimento Médico
- Profissão do Paciente
- Médico Responsável
- CRM do Médico
- Conclusão Médica

### Dados do Acidente de Trabalho
- Data do Acidente
- Contexto/Relato do Acidente
- Período de Recuperação

## 🔧 Troubleshooting

### Erro: "Credencial não encontrada"
**Solução**: Verifique se todas as credenciais foram adicionadas e se os IDs estão corretos no workflow.

### Erro: "Pasta não encontrada"
**Solução**: Copie o ID correto da pasta do Google Drive. A URL deve ser: `https://drive.google.com/drive/folders/AQUI_ESTA_O_ID`

### PDF não é processado
**Solução**: 
- Verifique se o PDF contém texto (não é apenas imagem)
- Confirme que o nome da pasta está correto
- Verifique se o arquivo foi salvado completamente

### Petição gerada está incompleta
**Solução**:
- Aumente o `maxOutputTokens` do Gemini para 8000
- Verifique se todos os campos obrigatórios estão no PDF
- Procure por erros na execução do workflow

## 📊 Monitoramento

Para acompanhar as execuções:

1. Vá em **Executions** no n8n
2. Veja o histórico de execuções
3. Clique em uma execução para ver detalhes
4. Analise os dados extraídos em cada step

## 🚨 Limitações e Considerações

⚠️ **Importante:**
- A geração de petições é **assistida por IA** e deve ser **revisada por um profissional jurídico**
- A ferramenta não substitui um advogado
- Verifique a conformidade com as leis locais
- Todos os documentos gerados devem ser auditados antes do uso

## 💡 Dicas de Uso

1. **Qualidade do PDF**: Quanto melhor a qualidade do PDF de entrada, melhor será a extração
2. **Informações Completas**: Certifique-se de que todas as informações obrigatórias estão no PDF
3. **Revisão**: Sempre revise a petição gerada antes de enviar para o cliente
4. **Template**: Customize o template do Google Docs para incluir logotipo e formatação específica
5. **Backup**: Mantenha backups dos documentos gerados

## 🤝 Contribuição

Este projeto é aberto para melhorias! Para contribuir:

1. Fork o repositório
2. Crie uma branch para sua feature (`git checkout -b feature/MinhaFeature`)
3. Commit suas mudanças (`git commit -m 'Add MinhaFeature'`)
4. Push para a branch (`git push origin feature/MinhaFeature`)
5. Abra um Pull Request

## 📞 Suporte

Para dúvidas ou problemas:

- Verifique a documentação do n8n: [docs.n8n.io](https://docs.n8n.io)
- Consulte a documentação do Google Gemini: [ai.google.dev](https://ai.google.dev)
- Abra uma issue no repositório

## 📄 Licença

Este projeto é disponibilizado sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.

---

## 🔐 Nota de Segurança

Este workflow processa dados sensíveis de clientes (CPF, RG, dados médicos). 

**Recomendações:**
- ✅ Use apenas em ambiente seguro
- ✅ Configure permissões adequadas no Google Drive
- ✅ Não compartilhe credenciais
- ✅ Revise logs regularmente
- ✅ Cumpra com LGPD e regulamentações locais de privacidade

---

**Última atualização**: Junho de 2024
**Versão**: 1.0.0
**Mantido por**: Seu Nome/Organização
