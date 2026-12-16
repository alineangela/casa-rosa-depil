# Requisitos obrigatórios de segurança

Estas instruções se aplicam a agentes de código e colaboradores. Preserve o comportamento existente e as regras específicas do projeto. Em caso de conflito, não enfraqueça controles de segurança.

- Nunca inclua senhas, tokens, chaves privadas, dados pessoais, dados de pacientes ou credenciais em código, fixtures, commits, logs, URLs, HTML, JavaScript distribuído ou artefatos públicos. Use segredos do ambiente de execução. Em caso de exposição, interrompa a publicação, informe o responsável sem reproduzir o segredo e solicite sua revogação/rotação.
- Faça autenticação e autorização no servidor para toda API privada. Negue por padrão; não confie em controles de interface, CORS, localStorage, identificadores enviados pelo cliente ou cabeçalhos de identidade não verificados. Valide o emissor, assinatura, audiência e expiração dos tokens federados.
- Restrinja acesso a registros pela identidade autenticada e pelo papel autorizado. Utilize consultas parametrizadas e valide tipo, tamanho, formato e escopo de entradas. Não exponha erros internos.
- Use cookies HttpOnly, Secure e SameSite adequado, expiração e revogação de sessões, proteção CSRF nas mutações e controles de origem quando aplicável. Use Argon2id, scrypt ou PBKDF2 com parâmetros adequados para senhas próprias. Utilize limite distribuído de requisições e tentativas de login nas rotas sensíveis.
- Use HTTPS, políticas de segurança HTTP apropriadas ao site, ausência de cache compartilhado para conteúdo privado e menor privilégio para integrações, CI e banco. Não faça alterações de políticas de acesso, permissões, DNS, dados ou credenciais de produção sem verificar impacto e caminho de recuperação.
- Mantenha dependências e ações de CI revisadas; valide alertas, use permissões mínimas e não execute código não confiável com segredos. Não introduza dependências sem necessidade.
- Escreva testes de regressão para acesso anônimo, credenciais inválidas, autorização entre usuários, entrada inválida e fluxos legítimos quando aplicável. Use exclusivamente dados sintéticos e mocks nos testes. Execute build, testes e verificações antes de publicar; informe resultados e limitações. Nunca declare que uma proteção foi validada sem evidência.
- Não faça merge de alterações que possam quebrar autenticação, pagamentos, agendamentos ou acesso a dados sem teste e estratégia de reversão. Preserve backups e confirme restauração antes de mudanças destrutivas. Não publique arquivos internos de configuração, instruções ou dados no diretório de assets.

Referências: https://owasp.org/www-project-application-security-verification-standard/ e https://cheatsheetseries.owasp.org/.
