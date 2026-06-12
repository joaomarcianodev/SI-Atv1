# Diretriz de Política de Segurança da Informação (PSI)

- **Organização:** E-Commerce TechVendas S.A.
- **Autor/Papel:** Gestor de Tecnologia da Informação (TI)
- **Data de Emissão:** Junho de 2026

## 1. Escopo e Definição da Organização
A **TechVendas S.A.** é uma empresa de comércio eletrônico (loja virtual). Nossa regra de negócio é estritamente dependente da Tecnologia da Informação. Uma falha de segurança ou indisponibilidade sistêmica compromete nosso plano de vida, gerando prejuízos financeiros, desconfiança dos clientes e perda de mercado para a concorrência. 

**Aplicabilidade:** Esta PSI aplica-se a todos os usuários que tenham contato com os ativos da empresa (funcionários, estagiários, pessoal terceirizado da limpeza e fornecedores).

## 2. Membros Envolvidos na Governança
O Comitê de Segurança da Informação é composto por:
* **Gestor de TI (Autor):** Responsável por antecipar problemas, implementar soluções e elaborar planos de contingência.
* **Diretor de Recursos Humanos:** Responsável pelo treinamento e sanções disciplinares.
* **Consultor Jurídico:** Responsável por garantir conformidade com a legislação de proteção de dados.
* **Analista de Cibersegurança:** Responsável pelas defesas de perímetro e criptografia.

## 3. Análise de Riscos e Locais Críticos
Os nossos "Ativos" incluem informações, suporte à informação (equipamentos e aplicações) e pessoas. Os locais críticos incluem nosso Datacenter físico, a infraestrutura de rede, os bancos de dados de clientes e a plataforma web. Os riscos mapeados foram:
* **Ameaças Físicas:** Desastres naturais, incêndios ou falhas de energia que causem indisponibilidade do Datacenter.
* **Ameaças Tecnológicas:** Ataques de Negação de Serviço (DoS/DDoS), Invasões, varreduras (Scans) e injeções de código (SQL Injection) contra a plataforma Web.
* **Ameaças Humanas:** Ataques de engenharia social, negligência na guarda de senhas e sabotagem interna, visto que o fator humano costuma ser o "elo mais fraco" da segurança.

## 4. Diretrizes de Segurança (A Tríade CIA)
A segurança da informação é a preservação da confidencialidade, integridade e disponibilidade. As regras práticas estabelecidas são:

### 4.1 Confidencialidade
*Garante que os recursos do sistema só possam ser lidos por usuários autorizados*.
* **Criptografia:** Todos os dados de clientes no banco de dados devem ser protegidos por algoritmos de criptografia simétrica (AES). As conexões web devem usar criptografia.
* **Controle de Acesso:** Adota-se o princípio do **Privilégio Mínimo**; os usuários operam com o mínimo de permissões possíveis para suas funções.

### 4.2 Integridade
*Garante que os recursos do sistema só possam ser modificados por usuários autorizados*.
* **Separação de Privilégios:** Operações financeiras críticas na plataforma exigem a autorização de dois gerentes (sistemas de proteção baseados em mais de um controle).
* **Defesa Web:** É obrigatório o uso de um Web Application Firewall (WAF) para identificar e bloquear requisições maliciosas e prevenir SQL Injection.

### 4.3 Disponibilidade
*Garante que os recursos devem estar sempre disponíveis aos usuários autorizados*.
* **Firewall de Perímetro:** Uso de Firewall de rede configurado para bloquear pacotes não solicitados, mitigando ataques de DoS (Negação de Serviço).
* **Plano de Contingência (Físico):** O Datacenter contará com nobreaks e geradores de energia. Rotinas de *backups* diários em sites secundários garantem a rápida restauração dos serviços.

## 5. Regras de Conduta e Consequências
1. **Default Seguro:** É estritamente proibido o uso de senhas padrões (em branco ou de fábrica).
2. Nenhuma credencial de acesso pode ser compartilhada ou anotada em meios visíveis.
3. Todo software e equipamento utilizado deve ser homologado pelo departamento de TI.

**Consequências pelo Descumprimento:** O não cumprimento das normas estabelecidas nesta PSI resultará em medidas disciplinares progressivas, desde advertências formais até a justa causa, sem prejuízo das medidas legais cabíveis em casos de danos à empresa ou aos clientes.

[Link da Apresentação deste PSI](https://youtu.be/Qa0nW1bbzRs)
