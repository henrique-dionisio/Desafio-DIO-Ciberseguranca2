# Desafio-DIO-Ciberseguranca2
Este projeto foi desenvolvido como parte do desafio prático da DIO com o objetivo de estudar, implementar e documentar o funcionamento de malwares simulados utilizando Python em ambiente totalmente controlado.

# 🛡️ Simulação de Malware com Python — Ransomware e Keylogger

## 📌 Descrição

Este projeto foi desenvolvido como parte do desafio prático da DIO com o objetivo de estudar, implementar e documentar o funcionamento de malwares simulados utilizando Python em ambiente totalmente controlado.

O laboratório aborda dois cenários clássicos de ameaças digitais:

- Ransomware Simulado
- Keylogger Simulado

Além da implementação prática, também foram analisadas estratégias de defesa, prevenção e conscientização contra ataques desse tipo.

---

# ⚠️ Aviso Legal

> Todo o conteúdo deste repositório possui finalidade exclusivamente educacional.
>
> Os testes e simulações foram realizados em ambiente isolado e controlado, sem qualquer intenção maliciosa.
>
> O uso indevido das técnicas apresentadas pode violar leis e políticas de segurança.

---

# 🎯 Objetivos do Projeto

- Compreender o funcionamento básico de Ransomwares;
- Entender como Keyloggers capturam informações;
- Simular ataques em ambiente seguro;
- Praticar programação Python aplicada à segurança ofensiva;
- Refletir sobre estratégias de mitigação e defesa;
- Desenvolver documentação técnica organizada;
- Utilizar o GitHub como portfólio técnico.

---

# 🖥️ Ambiente Utilizado

| Ferramenta | Finalidade |
|---|---|
| Python 3 | Desenvolvimento dos scripts |
| VS Code | Editor de código |
| Windows/Linux VM | Ambiente controlado |
| GitHub | Versionamento e documentação |

---

# 📂 Estrutura do Repositório

```txt
python-malware-simulation/
│
├── README.md
│
├── ransomware/
│   ├── encrypter.py
│   ├── decrypter.py
│   ├── README_RANSOMWARE.md
│   └── test_files/
│       ├── arquivo1.txt
│       └── arquivo2.txt
│
├── keylogger/
│   ├── keylogger.py
│   ├── logs.txt
│   └── README_KEYLOGGER.md
│
├── images/
│   ├── ransomware-test.png
│   ├── keylogger-test.png
│   └── email-log.png
│
└── docs/
    └── mitigacoes.md
```

---

# 🔐 Cenário 1 — Ransomware Simulado

## 📖 Objetivo

O objetivo deste laboratório foi compreender como um ransomware funciona através da criptografia de arquivos em ambiente controlado.

Foi desenvolvido um script simples em Python capaz de:

- Localizar arquivos de teste;
- Criptografar conteúdos;
- Simular mensagem de resgate;
- Descriptografar os arquivos posteriormente.

---

# 📁 Arquivos de Teste

Foram criados arquivos simples para simular dados do usuário.

## Exemplo

```txt
arquivo1.txt
arquivo2.txt
```

Conteúdo de exemplo:

```txt
Dados importantes do usuário.
```

---

# ⚙️ Funcionamento da Criptografia

O script utiliza criptografia simétrica para alterar o conteúdo dos arquivos.

## Bibliotecas Utilizadas

```python
from cryptography.fernet import Fernet
import os
```

---

# 🔒 Script de Criptografia

## Objetivo

- Ler arquivos;
- Criptografar conteúdo;
- Alterar extensão dos arquivos.

---

## Execução

```bash
python encrypter.py
```

---

## Resultado Obtido

Antes:

```txt
arquivo1.txt
```

Depois:

```txt
arquivo1.txt.ransom
```

---

# 💀 Mensagem de Resgate Simulada

Após a criptografia foi exibida uma mensagem simulando comportamento de ransomware real.

## Exemplo

```txt
Seus arquivos foram criptografados.

Para recuperar seus dados, realize o pagamento do resgate.

Esta é apenas uma simulação educacional.
```

---

# 🔓 Script de Descriptografia

## Objetivo

Restaurar os arquivos utilizando a chave correta.

---

## Execução

```bash
python decrypter.py
```

---

## Resultado

Os arquivos foram restaurados ao estado original.

---

# 🚨 Vulnerabilidades Exploradas

- Falta de backup;
- Execução de arquivos maliciosos;
- Usuário com privilégios excessivos;
- Falta de monitoramento de comportamento suspeito.

---

# 🛡️ Medidas de Mitigação

- Backup offline;
- Antivírus atualizado;
- Controle de permissões;
- Segmentação de rede;
- Monitoramento comportamental;
- Treinamento de usuários;
- Sandboxing de aplicações.

---

# ⌨️ Cenário 2 — Keylogger Simulado

## 📖 Objetivo

Simular o funcionamento básico de um Keylogger utilizando Python.

O script foi desenvolvido para:

- Capturar teclas digitadas;
- Armazenar em arquivo `.txt`;
- Simular comportamento furtivo;
- Simular envio automático de logs por e-mail.

---

# ⚙️ Bibliotecas Utilizadas

```python
from pynput.keyboard import Listener
import smtplib
import os
```

---

# ⌨️ Captura de Teclas

## Funcionamento

O script monitora eventos de teclado e registra as teclas pressionadas.

---

## Execução

```bash
python keylogger.py
```

---

# 📝 Registro em Arquivo

As teclas capturadas foram armazenadas em:

```txt
logs.txt
```

---

## Exemplo de Log

```txt
usuario
senha123
teste de captura
```

---

# 🕵️ Comportamento Furtivo

Durante os testes foram simuladas técnicas básicas de ocultação:

- Execução em segundo plano;
- Minimização do terminal;
- Redução de mensagens visuais.

---

# 📧 Simulação de Envio por E-mail

O script foi configurado para enviar automaticamente os logs capturados.

## Fluxo Simulado

```txt
Captura → Armazenamento → Envio de logs
```

---

# ⚠️ Riscos Demonstrados

- Roubo de credenciais;
- Captura de informações sensíveis;
- Comprometimento de contas;
- Espionagem digital.

---

# 🛡️ Medidas de Mitigação

- Antivírus com proteção comportamental;
- MFA;
- Monitoramento de processos;
- Firewall;
- Sandboxing;
- Educação contra phishing;
- Restrição de privilégios administrativos.

---

# 🔍 Reflexão Sobre Segurança

Os laboratórios demonstraram como ameaças aparentemente simples podem causar grande impacto em sistemas e usuários.

Foi possível observar que:

- A maioria dos ataques depende de falhas humanas;
- Senhas fracas e ausência de MFA aumentam riscos;
- Falta de backup facilita ataques de ransomware;
- Engenharia social é um dos principais vetores de infecção.

---

# 🧠 Aprendizados

Durante o desenvolvimento deste projeto foi possível compreender:

- Funcionamento básico de criptografia aplicada a ransomware;
- Captura de entrada de teclado com Python;
- Importância de monitoramento comportamental;
- Técnicas básicas de defesa contra malware;
- Necessidade de conscientização em segurança digital.

Além disso, o projeto reforçou conhecimentos sobre:

- Manipulação de arquivos em Python;
- Automação;
- Segurança ofensiva;
- Segurança defensiva;
- Documentação técnica.

---

# 📸 Evidências

As evidências do laboratório podem ser organizadas na pasta:

```txt
/images
```

## Sugestões de Capturas

- Execução do ransomware;
- Arquivos antes/depois;
- Mensagem de resgate;
- Execução do keylogger;
- Arquivo de logs;
- Simulação de envio de e-mail.

---

# 🔒 Estratégias de Defesa

## 🛡️ Antivírus

Soluções modernas utilizam:

- Assinaturas;
- Heurística;
- Detecção comportamental.

---

## 🔥 Firewall

Importante para:

- Bloquear conexões suspeitas;
- Restringir tráfego malicioso;
- Monitorar comunicação externa.

---

## 📦 Sandboxing

Permite executar arquivos suspeitos em ambientes isolados.

---

## 👨‍🏫 Conscientização do Usuário

Uma das principais formas de prevenção.

Boas práticas:

- Não abrir anexos desconhecidos;
- Verificar links suspeitos;
- Utilizar MFA;
- Atualizar sistemas regularmente.

---

# 🚀 Conclusão

Este projeto permitiu compreender na prática o comportamento básico de ameaças digitais amplamente utilizadas em ataques reais.

Embora simplificados para fins educacionais, os laboratórios demonstraram como ransomwares e keyloggers podem impactar sistemas vulneráveis e reforçaram a importância de estratégias defensivas robustas.

O desafio também contribuiu para o desenvolvimento de habilidades práticas em:

- Python aplicado à segurança;
- Simulação de ameaças;
- Segurança ofensiva;
- Defesa cibernética;
- Documentação técnica;
- Pesquisa em cibersegurança.

---

# 👨‍💻 Autor

Projeto desenvolvido para fins educacionais como parte do desafio da DIO.

---
