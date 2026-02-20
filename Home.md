## PRINCIPIIO DA DEFESA DE PROFUNDIADADE 

- Definicao: 
    - camamadas multiplas de proteção para redução de riscos 

- Prinpais elementos:
    - Autenticação
    - Proteção de dados
    - MOnitoramento e resposta

- Pricipio do privilegio mininmo 
    - Cada modulo do sistema deve operar com as menores permissoes possiveis 
        - Ex.: Dar permissão de admin pra qualquer usuário
        - Correto: Criar niveis de acesso, permitindo apenas o minimo para cada modulo 

- Redução da superficie de ataque
    - Diminuir os pontos de entrada do sistema para minimizar riscos
        - Ex.: 
            - Remover serviços nao utilizados 
            - Evitar expor apis desnecessarias 
            - Utilizar whitelist em vez de blacklist (white = quem pode ver; black = quem nao pode ver)

- Melhores práticas 
    - Validação e sanitização de entradas (deixar o usuario digitar apenas o que é esperado)
    - Uso de criptografia adequada e trafego de dados (resolve SQL Injection)
    - Monitoramento continuo e auditoria de logs (consome processamento)
    - Manutenção de dependencias e aplicações de patches de segurança (pode acontecer da versão tiver um falha de segurança que na nova versão é corrigida)


    








