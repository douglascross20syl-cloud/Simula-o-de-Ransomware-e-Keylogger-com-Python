Simulação de Ransomware e Keylogger com Python

Projeto desenvolvido para o desafio da DIO — Cibersegurança

1. Introdução

Este projeto tem como objetivo estudar o funcionamento de dois tipos de malware: Ransomware e Keylogger, utilizando Python em um contexto educacional e controlado.

O projeto busca compreender como essas ameaças funcionam, quais riscos representam para usuários e organizações e quais medidas podem ser utilizadas para prevenir e identificar comportamentos maliciosos.

Devido às limitações de hardware, a atividade foi adaptada para uma abordagem de estudo, documentação e demonstrações seguras.

2. Objetivos

- Compreender o funcionamento de Ransomware.
- Estudar criptografia e descriptografia de arquivos.
- Compreender o comportamento de Keyloggers.
- Conhecer bibliotecas Python relacionadas à segurança.
- Identificar riscos associados a malwares.
- Estudar técnicas de detecção e prevenção.
- Documentar os conhecimentos utilizando GitHub.

3. Tecnologias e ferramentas

Tecnologia| Finalidade
Python| Linguagem utilizada nos exemplos.
Cryptography| Biblioteca para operações criptográficas.
Fernet| Mecanismo de criptografia simétrica autenticada.
Tkinter| Interface para demonstração controlada de digitação.
GitHub| Compartilhamento da documentação.

4. Ransomware

4.1 O que é Ransomware?

Ransomware é um tipo de malware que impede o acesso a arquivos ou sistemas, geralmente por meio de criptografia, e exige um pagamento para supostamente devolver o acesso.

Esse tipo de ameaça pode causar prejuízos financeiros, interrupções operacionais e perda de informações.

4.2 Como funciona?

Em um cenário malicioso, o ransomware pode:

1. Acessar arquivos da vítima.
2. Criptografar os arquivos.
3. Impedir o acesso aos dados originais.
4. Apresentar uma mensagem de resgate.
5. Exigir pagamento para tentar recuperar as informações.

4.3 Simulação educacional

A demonstração proposta utiliza somente arquivos fictícios criados especificamente para o laboratório.

O objetivo é demonstrar a diferença entre um arquivo original, uma versão criptografada e a recuperação por descriptografia.

A simulação deve utilizar arquivos individuais de teste, sem acessar pastas pessoais ou documentos reais.

4.4 Biblioteca Fernet

A biblioteca Cryptography disponibiliza o Fernet, que permite criptografia simétrica autenticada.

Na prática, uma chave é utilizada para criptografar e descriptografar os dados.

Documentação:
https://cryptography.io/en/latest/fernet/

5. Keylogger

5.1 O que é um Keylogger?

Keylogger é um programa capaz de registrar teclas digitadas em um dispositivo.

Dependendo de sua implementação e finalidade, pode ser utilizado para monitoramento autorizado ou para capturar informações de maneira maliciosa.

5.2 Riscos

- Captura de informações confidenciais.
- Exposição de senhas.
- Roubo de dados pessoais.
- Comprometimento de contas.
- Violação de privacidade.

5.3 Simulação segura

Para fins educacionais, a demonstração utiliza um campo de texto próprio, no qual o usuário digita informações fictícias.

O objetivo é demonstrar como os eventos de digitação podem ser registrados em um arquivo de texto dentro do laboratório.

A simulação não monitora o teclado global do computador, não captura senhas de outros aplicativos e não transmite informações por e-mail.

5.4 Biblioteca Tkinter

Tkinter é uma biblioteca do Python utilizada para desenvolver interfaces gráficas.

Ela permite criar uma janela com um campo de texto e acompanhar os eventos de digitação dentro da própria aplicação.

Documentação:
https://docs.python.org/3/library/tkinter.html

6. Comparação entre Ransomware e Keylogger

Característica| Ransomware| Keylogger
Objetivo| Bloquear acesso a dados| Registrar digitação
Principal risco| Perda de disponibilidade| Exposição de informações
Impacto| Interrupção de atividades| Roubo de credenciais
Prevenção| Backups e proteção de endpoints| Antivírus e monitoramento

7. Estratégias de defesa

7.1 Antivírus e EDR

Utilizar soluções de segurança capazes de identificar comportamentos suspeitos, bloquear arquivos maliciosos e monitorar atividades nos dispositivos.

7.2 Firewall

Configurar regras para controlar conexões de entrada e saída, reduzindo comunicações não autorizadas.

7.3 Backup

Manter cópias de segurança periódicas, preferencialmente isoladas ou imutáveis, e testar regularmente a recuperação dos arquivos.

7.4 Sandboxing

Executar arquivos suspeitos em ambientes isolados, evitando que possíveis ameaças comprometam o sistema principal.

7.5 Conscientização dos usuários

- Não abrir anexos desconhecidos.
- Evitar links suspeitos.
- Não baixar programas de fontes desconhecidas.
- Utilizar senhas fortes.
- Ativar autenticação multifator.
- Manter sistemas atualizados.

8. Limitações do projeto

O projeto foi adaptado devido às limitações de hardware para execução de determinados ambientes de laboratório.

As atividades foram direcionadas ao estudo conceitual e às demonstrações seguras, sem implementar funcionalidades de monitoramento oculto, captura de credenciais ou propagação de malware.

Os cenários de comportamento malicioso são apresentados para fins de compreensão e prevenção.

9. Conclusão

O desenvolvimento deste projeto permitiu compreender dois tipos importantes de ameaças digitais: Ransomware e Keylogger.

Foi possível estudar o impacto dessas ameaças, compreender conceitos de criptografia e identificar medidas de segurança que ajudam a proteger informações e dispositivos.

A atividade também reforçou a importância da conscientização dos usuários, da realização de backups e da utilização de ferramentas de proteção.

O conhecimento sobre o funcionamento dos malwares é fundamental para profissionais de cibersegurança, pois permite identificar ameaças, avaliar riscos e desenvolver estratégias de defesa.

10. Referências

- Python: https://www.python.org/
- Python Documentation: https://docs.python.org/3/
- Cryptography: https://cryptography.io/en/latest/
- Fernet: https://cryptography.io/en/latest/fernet/
- Tkinter: https://docs.python.org/3/library/tkinter.html
- GitHub: https://docs.github.com/

---

Projeto desenvolvido como atividade educacional de Cibersegurança — DIO.
