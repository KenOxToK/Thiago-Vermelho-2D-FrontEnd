# EcoSP

Projeto integrador com back-end e front-end do programa EcoSP, de logística reversa em São Paulo. A API em PHP com MySQL controla ecopontos, agendamentos de descarte e bonificação em EcoPoints. O front-end é uma SPA em HTML, CSS e JavaScript puros que consome essa API.

## Estrutura

```
ecosp/
├── api/                  API RESTful em PHP
│   ├── index.php         roteador
│   ├── handlers.php      regras de negócio e rotas
│   ├── lib.php           utilitários (JSON, PDO, validações)
│   ├── config.php        configuração do banco
│   ├── .htaccess         reescrita de URLs para o index.php
│   └── uploads/          fotos enviadas
├── database/
│   └── schema.sql        criação e carga inicial do ecosp_db
└── front/                aplicação web
    ├── index.html
    ├── style.css
    ├── script.js
    ├── config.js         endereço da API
    └── fallback.js       dados de demonstração se a API estiver fora do ar
```

## Requisitos

- PHP 7.4 ou superior, com as extensões `pdo_mysql`, `mbstring` e `fileinfo`
- MySQL 5.7+ ou MariaDB 10.3+ (o `CHECK` do schema só é aplicado a partir do MySQL 8.0.16 e do MariaDB 10.2.1)
- Apache com `mod_rewrite` e `AllowOverride All`, como no XAMPP e na Hostinger

## Como rodar localmente

1. Importe o banco. No terminal:

   ```
   mysql -u root -p < database/schema.sql
   ```

   O script cria o banco `ecosp_db`, as tabelas e os dados iniciais. Também dá para importar o arquivo pelo phpMyAdmin.

2. Configure o acesso ao banco. Crie `api/config.local.php`, que não vai para o Git:

   ```php
   <?php
   return [
       'db_host' => 'localhost',
       'db_name' => 'ecosp_db',
       'db_user' => 'root',
       'db_pass' => '',
   ];
   ```

   Também é possível usar as variáveis de ambiente `ECOSP_DB_HOST`, `ECOSP_DB_NAME`, `ECOSP_DB_USER` e `ECOSP_DB_PASS`.

3. Copie a pasta do projeto para o servidor web (por exemplo, `htdocs/ecosp` no XAMPP) e abra:

   - API: `http://localhost/ecosp/api/categories`
   - Front: `http://localhost/ecosp/front/`

   Alternativa sem Apache, só para testes: `php -S localhost:8000 -t api api/index.php`. Nesse caso, em `front/config.js` use `window.ECOSP_API_URL = "http://localhost:8000";` e abra o front por um servidor estático.

## Banco de dados

| Tabela | Função |
| --- | --- |
| `categories` | Tipos de resíduo, com `points_per_kg` |
| `ecopoints` | Postos de coleta, com bairro, zona e horário |
| `ecopoint_categories` | Relação N:N entre ecopontos e categorias aceitas |
| `schedules` | Agendamentos de descarte, com protocolo, peso, pontos, status e foto |

Relacionamentos: `ecopoint_categories` liga `ecopoints` a `categories`. Cada linha de `schedules` aponta para um ecoponto e para uma categoria por chave estrangeira.

Dados de teste: os e-mails `carlos@email.com` e `ana.paula@email.com` já têm agendamentos.

## Rotas da API

| Método e rota | Descrição |
| --- | --- |
| `GET /categories` | Lista as categorias e suas pontuações por kg |
| `GET /ecopoints?category_id=&neighborhood=` | Lista ecopontos com `accepted_categories`, com filtros opcionais |
| `POST /schedules` | Cria um agendamento (retorna `201`) |
| `POST /schedules/upload-photo` | Anexa uma foto ao protocolo (campos `protocol` e `photo`, retorna `201`) |
| `GET /schedules/citizen/{email}` | Histórico e saldo do cidadão (`404` se não houver agendamentos) |

### Regras do agendamento

- Todos os campos são obrigatórios: `citizen_name`, `citizen_email`, `ecopoint_id`, `category_id`, `weight_kg` e `scheduled_date`.
- O e-mail precisa ter formato válido.
- `weight_kg` deve ser maior que zero. Caso contrário, a API responde `422`.
- A data não pode ser anterior ao dia atual (fuso de São Paulo).
- O ecoponto precisa aceitar a categoria escolhida. Se não aceitar, a API responde `422` com mensagem explicativa.
- `ecopoints_earned = round(weight_kg * points_per_kg)`.
- O protocolo tem o formato `ECO-2026-XXXXX`, com 5 caracteres alfanuméricos aleatórios e checagem de unicidade.
- O registro é gravado com status `Pendente`.

Erros de validação voltam como `{"message": "...", "errors": {"campo": "..."}}`.

### Exemplo

```
curl -X POST http://localhost/ecosp/api/schedules \
  -H "Content-Type: application/json" \
  -d '{"citizen_name":"Ana Paula Silva","citizen_email":"ana.paula@email.com","ecopoint_id":1,"category_id":1,"weight_kg":3.5,"scheduled_date":"2026-12-20"}'
```

### Upload de fotos

O arquivo é salvo em `api/uploads/` com o nome original, como pede o enunciado. O nome só é saneado: caracteres perigosos viram `_`. Só são aceitas imagens JPG, PNG, GIF e WEBP, e o conteúdo é verificado. Dois envios com o mesmo nome sobrescrevem o arquivo anterior.

## Publicação

O GitHub Pages hospeda só arquivos estáticos, então ele serve para o `front/` mas não executa PHP nem MySQL. Para o site público funcionar de ponta a ponta:

1. Publique a API e o banco em uma hospedagem com PHP e MySQL, como a Hostinger.
   - Crie o banco e o usuário pelo painel.
   - Importe `database/schema.sql`. Se a hospedagem prefixar o nome do banco, apague as duas primeiras linhas do arquivo (`CREATE DATABASE` e `USE`) antes de importar.
   - Informe as credenciais em `api/config.local.php`.
   - Dê permissão de escrita à pasta `api/uploads`.
2. Edite `front/config.js` com o endereço público da API. Se o front estiver em HTTPS, a API também precisa estar:

   ```js
   window.ECOSP_API_URL = "https://seu-dominio.com/api";
   ```

3. Publique o conteúdo de `front/` no GitHub Pages (ou na mesma hospedagem da API). A API já libera CORS para qualquer origem.

Se a API estiver fora do ar, o front mostra um aviso e usa dados de demonstração nas telas Início e Ecopontos. Agendamento, upload e extrato dependem da API.

## Front-end

Telas: Início, Ecopontos, Agendar, Extrato e Recompensas, com splash de 3 segundos, tema claro e escuro e modal de newsletter após 20 segundos.

- O extrato usa o e-mail informado pelo cidadão, que fica salvo no navegador.
- O saldo é o total de EcoPoints da API menos os resgates feitos nas Recompensas. Os resgates ficam salvos no `localStorage`.
