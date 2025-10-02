# trabalho 
// Erick Vinicius 
// 24114290080
# Creating project files and zipping them for the user to download.
import os, json, zipfile, textwrap, pathlib
project_root = "/mnt/data/api-rest-projeto"
os.makedirs(project_root, exist_ok=True)

# Create package.json
package_json = {
  "name": "api-rest-projeto",
  "version": "1.0.0",
  "main": "src/server.js",
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js"
  },
  "dependencies": {
    "express": "^4.18.2"
  },
  "devDependencies": {
    "nodemon": "^2.0.22"
  }
}
with open(os.path.join(project_root, "package.json"), "w", encoding="utf-8") as f:
    json.dump(package_json, f, indent=2)

# Create README.md
readme = textwrap.dedent("""
# API REST – Projeto de Grupo

Projeto exemplo para a disciplina: API REST com Node.js + Express.
Contém 5 CRUDs em memória, validações básicas, Postman collection e issues para GitHub.

## Como rodar
- Node.js 16+ recomendado
- Instalar dependências: `npm install`
- Rodar em desenvolvimento: `npm run dev` (nodemon)
- Ou: `npm start`

O servidor roda por padrão na porta 3000 e expõe as rotas em `/api/v1/...`.
Dados são armazenados em memória (arrays) — reiniciar o servidor limpa os dados.

## Endpoints (resumo)
Cada recurso tem rotas: `GET /`, `GET /:id`, `POST /`, `PUT /:id`, `DELETE /:id`

Recursos implementados:
- /api/v1/produtos
- /api/v1/usuarios
- /api/v1/pedidos
- /api/v1/categorias
- /api/v1/avaliacoes

Veja exemplos completos na Postman Collection (arquivo `postman_collection_v2.1.json`).

## Integrantes (exemplo)
- Aluno A — @githubA — Implementou Produtos, README
- Aluno B — @githubB — Implementou Usuários e Postman
- Aluno C — @githubC — Implementou Pedidos e Issues

> Alterem os nomes e as contribuições reais antes de entregar

""")
with open(os.path.join(project_root, "README.md"), "w", encoding="utf-8") as f:
    f.write(readme)

# Create src structure
src_dir = os.path.join(project_root, "src")
routes_dir = os.path.join(src_dir, "routes")
middlewares_dir = os.path.join(src_dir, "middlewares")
os.makedirs(routes_dir, exist_ok=True)
os.makedirs(middlewares_dir, exist_ok=True)

# server.js
server_js = textwrap.dedent("""
const express = require('express');
const app = express();
const port = process.env.PORT || 3000;

app.use(express.json());

const produtosRouter = require('./routes/produtos');
const usuariosRouter = require('./routes/usuarios');
const pedidosRouter = require('./routes/pedidos');
const categoriasRouter = require('./routes/categorias');
const avaliacoesRouter = require('./routes/avaliacoes');

app.use('/api/v1/produtos', produtosRouter);
app.use('/api/v1/usuarios', usuariosRouter);
app.use('/api/v1/pedidos', pedidosRouter);
app.use('/api/v1/categorias', categoriasRouter);
app.use('/api/v1/avaliacoes', avaliacoesRouter);

// 404
const notFound = require('./middlewares/notFound');
app.use(notFound);

// Error handler
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(err.status || 500).json({ error: err.message || 'Internal Server Error' });
});

app.listen(port, () => console.log(`Server rodando na porta ${port}`));
""")
with open(os.path.join(src_dir, "server.js"), "w", encoding="utf-8") as f:
    f.write(server_js)

# middlewares
validate_body_js = textwrap.dedent("""
function validateBody(requiredFields) {
  return (req, res, next) => {
    const missing = [];
    for (const f of requiredFields) {
      if (req.body[f] === undefined || req.body[f] === null || req.body[f] === '') missing.push(f);
    }
    if (missing.length) return res.status(400).json({ error: 'Campos obrigatórios faltando', missing });
    next();
  };
}

module.exports = validateBody;
""")
with open(os.path.join(middlewares_dir, "validateBody.js"), "w", encoding="utf-8") as f:
    f.write(validate_body_js)

not_found_js = textwrap.dedent("""
module.exports = (req, res) => {
  res.status(404).json({ error: 'Endpoint não encontrado' });
};
""")
with open(os.path.join(middlewares_dir, "notFound.js"), "w", encoding="utf-8") as f:
    f.write(not_found_js)

# Route templates for 5 resources
routes_templates = {}

routes_templates['produtos.js'] = textwrap.dedent("""
const express = require('express');
const router = express.Router();
const validateBody = require('../middlewares/validateBody');

let produtos = [];
let nextId = 1;

router.get('/', (req, res) => res.json(produtos));

router.get('/:id', (req, res) => {
  const id = Number(req.params.id);
  const p = produtos.find(x => x.id === id);
  if (!p) return res.status(404).json({ error: 'Produto não encontrado' });
  res.json(p);
});

router.post('/', validateBody(['nome', 'preco', 'categoriaId']), (req, res) => {
  const { nome, descricao = '', preco, categoriaId, estoque = 0 } = req.body;
  const novo = { id: nextId++, nome, descricao, preco: Number(preco), categoriaId: Number(categoriaId), estoque: Number(estoque) };
  produtos.push(novo);
  res.status(201).json(novo);
});

router.put('/:id', validateBody(['nome', 'preco', 'categoriaId']), (req, res) => {
  const id = Number(req.params.id);
  const idx = produtos.findIndex(x => x.id === id);
  if (idx === -1) return res.status(404).json({ error: 'Produto não encontrado' });
  const { nome, descricao = '', preco, categoriaId, estoque = 0 } = req.body;
  produtos[idx] = { id, nome, descricao, preco: Number(preco), categoriaId: Number(categoriaId), estoque: Number(estoque) };
  res.json(produtos[idx]);
});

router.delete('/:id', (req, res) => {
  const id = Number(req.params.id);
  const idx = produtos.findIndex(x => x.id === id);
  if (idx === -1) return res.status(404).json({ error: 'Produto não encontrado' });
  const removed = produtos.splice(idx, 1)[0];
  res.json({ message: 'Produto removido', removed });
});

module.exports = router;
""")

routes_templates['usuarios.js'] = textwrap.dedent("""
const express = require('express');
const router = express.Router();
const validateBody = require('../middlewares/validateBody');

let usuarios = [];
let nextId = 1;

router.get('/', (req, res) => res.json(usuarios));

router.get('/:id', (req, res) => {
  const id = Number(req.params.id);
  const u = usuarios.find(x => x.id === id);
  if (!u) return res.status(404).json({ error: 'Usuário não encontrado' });
  res.json(u);
});

router.post('/', validateBody(['nome', 'email']), (req, res) => {
  const { nome, email, senha = '', telefone = '', endereco = '' } = req.body;
  const novo = { id: nextId++, nome, email, senha, telefone, endereco };
  usuarios.push(novo);
  res.status(201).json(novo);
});

router.put('/:id', validateBody(['nome', 'email']), (req, res) => {
  const id = Number(req.params.id);
  const idx = usuarios.findIndex(x => x.id === id);
  if (idx === -1) return res.status(404).json({ error: 'Usuário não encontrado' });
  const { nome, email, senha = '', telefone = '', endereco = '' } = req.body;
  usuarios[idx] = { id, nome, email, senha, telefone, endereco };
  res.json(usuarios[idx]);
});

router.delete('/:id', (req, res) => {
  const id = Number(req.params.id);
  const idx = usuarios.findIndex(x => x.id === id);
  if (idx === -1) return res.status(404).json({ error: 'Usuário não encontrado' });
  const removed = usuarios.splice(idx, 1)[0];
  res.json({ message: 'Usuário removido', removed });
});

module.exports = router;
""")

routes_templates['categorias.js'] = textwrap.dedent("""
const express = require('express');
const router = express.Router();
const validateBody = require('../middlewares/validateBody');

let categorias = [];
let nextId = 1;

router.get('/', (req, res) => res.json(categorias));

router.get('/:id', (req, res) => {
  const id = Number(req.params.id);
  const c = categorias.find(x => x.id === id);
  if (!c) return res.status(404).json({ error: 'Categoria não encontrada' });
  res.json(c);
});

router.post('/', validateBody(['nome']), (req, res) => {
  const { nome, descricao = '' } = req.body;
  const novo = { id: nextId++, nome, descricao };
  categorias.push(novo);
  res.status(201).json(novo);
});

router.put('/:id', validateBody(['nome']), (req, res) => {
  const id = Number(req.params.id);
  const idx = categorias.findIndex(x => x.id === id);
  if (idx === -1) return res.status(404).json({ error: 'Categoria não encontrada' });
  const { nome, descricao = '' } = req.body;
  categorias[idx] = { id, nome, descricao };
  res.json(categorias[idx]);
});

router.delete('/:id', (req, res) => {
  const id = Number(req.params.id);
  const idx = categorias.findIndex(x => x.id === id);
  if (idx === -1) return res.status(404).json({ error: 'Categoria não encontrada' });
  const removed = categorias.splice(idx, 1)[0];
  res.json({ message: 'Categoria removida', removed });
});

module.exports = router;
""")

routes_templates['avaliacoes.js'] = textwrap.dedent("""
const express = require('express');
const router = express.Router();
const validateBody = require('../middlewares/validateBody');

let avaliacoes = [];
let nextId = 1;

router.get('/', (req, res) => res.json(avaliacoes));

router.get('/:id', (req, res) => {
  const id = Number(req.params.id);
  const a = avaliacoes.find(x => x.id === id);
  if (!a) return res.status(404).json({ error: 'Avaliação não encontrada' });
  res.json(a);
});

router.post('/', validateBody(['produtoId', 'usuarioId', 'nota']), (req, res) => {
  const { produtoId, usuarioId, nota, comentario = '' } = req.body;
  const novo = { id: nextId++, produtoId: Number(produtoId), usuarioId: Number(usuarioId), nota: Number(nota), comentario, data: new Date().toISOString() };
  avaliacoes.push(novo);
  res.status(201).json(novo);
});

router.put('/:id', validateBody(['produtoId', 'usuarioId', 'nota']), (req, res) => {
  const id = Number(req.params.id);
  const idx = avaliacoes.findIndex(x => x.id === id);
  if (idx === -1) return res.status(404).json({ error: 'Avaliação não encontrada' });
  const { produtoId, usuarioId, nota, comentario = '' } = req.body;
  avaliacoes[idx] = { id, produtoId: Number(produtoId), usuarioId: Number(usuarioId), nota: Number(nota), comentario, data: new Date().toISOString() };
  res.json(avaliacoes[idx]);
});

router.delete('/:id', (req, res) => {
  const id = Number(req.params.id);
  const idx = avaliacoes.findIndex(x => x.id === id);
  if (idx === -1) return res.status(404).json({ error: 'Avaliação não encontrada' });
  const removed = avaliacoes.splice(idx, 1)[0];
  res.json({ message: 'Avaliação removida', removed });
});

module.exports = router;
""")

routes_templates['pedidos.js'] = textwrap.dedent("""
const express = require('express');
const router = express.Router();
const validateBody = require('../middlewares/validateBody');

let pedidos = [];
let nextPedidoId = 1;

router.get('/', (req, res) => res.json(pedidos));

router.get('/:id', (req, res) => {
  const id = Number(req.params.id);
  const p = pedidos.find(x => x.id === id);
  if (!p) return res.status(404).json({ error: 'Pedido não encontrado' });
  res.json(p);
});

router.post('/', validateBody(['usuarioId', 'itens']), (req, res) => {
  const { usuarioId, itens } = req.body;
  if (!Array.isArray(itens) || itens.length === 0) return res.status(400).json({ error: 'Itens do pedido inválidos' });
  let total = 0;
  for (const it of itens) {
    if (!it.produtoId || !it.quantidade || !it.precoUnitario) return res.status(400).json({ error: 'Item sem campos obrigatórios' });
    total += Number(it.quantidade) * Number(it.precoUnitario);
  }
  const novo = { id: nextPedidoId++, usuarioId: Number(usuarioId), itens, total, status: 'pendente', criadoEm: new Date().toISOString() };
  pedidos.push(novo);
  res.status(201).json(novo);
});

router.put('/:id', (req, res) => {
  const id = Number(req.params.id);
  const idx = pedidos.findIndex(x => x.id === id);
  if (idx === -1) return res.status(404).json({ error: 'Pedido não encontrado' });
  const { status } = req.body;
  if (!status) return res.status(400).json({ error: 'Campo status obrigatório' });
  pedidos[idx].status = status;
  res.json(pedidos[idx]);
});

router.delete('/:id', (req, res) => {
  const id = Number(req.params.id);
  const idx = pedidos.findIndex(x => x.id === id);
  if (idx === -1) return res.status(404).json({ error: 'Pedido não encontrado' });
  const removed = pedidos.splice(idx, 1)[0];
  res.json({ message: 'Pedido removido', removed });
});

module.exports = router;
""")

# write route files
for fname, content in routes_templates.items():
    with open(os.path.join(routes_dir, fname), "w", encoding="utf-8") as f:
        f.write(content)

# Create issues folder and example issues
issues_dir = os.path.join(project_root, "issues")
os.makedirs(issues_dir, exist_ok=True)
issues = {
    "01-inicializacao.md": "# Issue: Configuração inicial do projeto\n\n- [ ] Criar repositório no GitHub\n- [ ] Estrutura de pastas\n- [ ] package.json\n- [ ] server.js e middlewares\n\nAssignees: @usuarioA\n",
    "02-crud-produtos.md": "# Issue: Implementar CRUD de Produtos\n\n- [ ] rotas GET/POST/PUT/DELETE\n- [ ] validações\n- [ ] testes Postman\n\nAssignees: @usuarioA, @usuarioB\n",
    "03-crud-usuarios.md": "# Issue: Implementar CRUD de Usuários\n\n- [ ] rotas GET/POST/PUT/DELETE\n- [ ] validações\n\nAssignees: @usuarioB\n",
    "04-crud-pedidos.md": "# Issue: Implementar CRUD de Pedidos\n\n- [ ] criar pedido com itens\n- [ ] calcular total\n- [ ] alterar status\n\nAssignees: @usuarioC\n",
    "05-crud-categorias.md": "# Issue: Implementar CRUD de Categorias\n\nAssignees: @usuarioA\n",
    "06-crud-avaliacoes.md": "# Issue: Implementar CRUD de Avaliações\n\nAssignees: @usuarioC\n",
    "07-documentacao-postman.md": "# Issue: Criar Postman Collection e documentar endpoints\n\n- [ ] Criar requests para cada rota\n- [ ] Incluir bodies de exemplo\n- [ ] Exportar collection v2.1\n\nAssignees: @usuarioB\n"
}
for name, content in issues.items():
    with open(os.path.join(issues_dir, name), "w", encoding="utf-8") as f:
        f.write(content)

# Create a Postman collection with items for each route (basic)
collection = {
  "info": {
    "name": "API-Rest-Grupo-Template",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": []
}

base = {
    "protocol": "http",
    "host": ["localhost"],
    "port": "3000",
    "path_base": ["api","v1"]
}

resources = {
    "produtos": {
        "postBody": {"nome":"Caneca","descricao":"Caneca 300ml","preco":29.9,"categoriaId":1,"estoque":10}
    },
    "usuarios": {
        "postBody": {"nome":"João","email":"joao@example.com","senha":"senha123","telefone":"11999999999","endereco":"Rua A, 123"}
    },
    "categorias": {"postBody": {"nome":"Cozinha","descricao":"Produtos para cozinha"}},
    "avaliacoes": {"postBody": {"produtoId":1,"usuarioId":1,"nota":5,"comentario":"Ótimo!"}},
    "pedidos": {"postBody": {"usuarioId":1,"itens":[{"produtoId":1,"quantidade":2,"precoUnitario":29.9}] }}
}

# helper to create item
def create_item(name, method, path, body_example=None):
    url = {
        "raw": f"http://localhost:3000/api/v1/{path}",
        "protocol": "http",
        "host": ["localhost"],
        "port": "3000",
        "path": ["api","v1"] + path.split('/')
    }
    item = {
        "name": name,
        "request": {
            "method": method,
            "header": [{"key":"Content-Type","value":"application/json"}] if method in ["POST","PUT"] else [],
            "body": {"mode":"raw","raw": json.dumps(body_example, indent=2)} if body_example else {},
            "url": url
        }
    }
    return item

# add collection items for each resource endpoints
for res, ex in resources.items():
    collection['item'].append(create_item(f"Listar {res}", "GET", res))
    collection['item'].append(create_item(f"Obter {res} por id", "GET", f"{res}/:id"))
    collection['item'].append(create_item(f"Criar {res}", "POST", res, ex.get("postBody")))
    collection['item'].append(create_item(f"Atualizar {res}", "PUT", f"{res}/:id", ex.get("postBody")))
    collection['item'].append(create_item(f"Deletar {res}", "DELETE", f"{res}/:id"))

with open(os.path.join(project_root, "postman_collection_v2.1.json"), "w", encoding="utf-8") as f:
    json.dump(collection, f, indent=2, ensure_ascii=False)

# Create a zip of the project
zip_path = "/mnt/data/api-rest-projeto.zip"
with zipfile.ZipFile(zip_path, 'w', zipfile.ZIP_DEFLATED) as zf:
    for root, dirs, files in os.walk(project_root):
        for file in files:
            filepath = os.path.join(root, file)
            arcname = os.path.relpath(filepath, os.path.join(project_root, ".."))
            zf.write(filepath, arcname)

zip_path

