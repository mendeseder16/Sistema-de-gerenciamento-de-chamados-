# Sistema-de-gerenciamento-de-chamados-
Sistema para gerenciar chamados
Desenvolver um Sistema de Gerenciamento de Chamados com um front-end e um back-end pode ser um projeto desafiador, mas é uma ótima oportunidade para aplicar os conhecimentos de desenvolvimento Full-Stack. Aqui está uma visão geral da estrutura, tecnologias, e a implementação básica do sistema.

### Tecnologias

**Back-End:**
- Node.js com Express
- MongoDB (ou MySQL)
- Mongoose (para MongoDB) ou Sequelize (para MySQL)
- JWT (para autenticação)

**Front-End:**
- React (ou Angular/Vue.js)
- Axios (para chamadas de API)
- CSS (ou bibliotecas como Bootstrap/Tailwind)

### Estrutura do Projeto

1. **Back-End**
   ```
   backend/
   ├── models/
   │   ├── User.js
   │   ├── Ticket.js
   ├── routes/
   │   ├── auth.js
   │   ├── tickets.js
   ├── middleware/
   │   └── auth.js
   ├── config/
   │   └── db.js
   ├── .env
   └── server.js
   ```

2. **Front-End**
   ```
   frontend/
   ├── public/
   ├── src/
   │   ├── components/
   │   │   ├── AdminPanel.js
   │   │   ├── TechnicianPanel.js
   │   │   ├── ClientPanel.js
   │   ├── App.js
   │   ├── index.js
   │   ├── api.js
   └── package.json
   ```

### Back-End

#### 1. **Configuração de Conexão com o MongoDB (`config/db.js`)**
```javascript
const mongoose = require('mongoose');
const dotenv = require('dotenv');

dotenv.config();

const connectDB = async () => {
    try {
        await mongoose.connect(process.env.MONGO_URI, {
            useNewUrlParser: true,
            useUnifiedTopology: true,
        });
        console.log('MongoDB conectado');
    } catch (error) {
        console.error(`Erro ao conectar: ${error.message}`);
        process.exit(1);
    }
};

module.exports = connectDB;
```

#### 2. **Modelo de Usuário (`models/User.js`)**
```javascript
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const UserSchema = new mongoose.Schema({
    username: { type: String, required: true, unique: true },
    password: { type: String, required: true },
    role: { type: String, enum: ['admin', 'technician', 'client'], required: true }
});

UserSchema.pre('save', async function(next) {
    if (!this.isModified('password')) return next();
    this.password = await bcrypt.hash(this.password, 10);
    next();
});

UserSchema.methods.matchPassword = async function(enteredPassword) {
    return await bcrypt.compare(enteredPassword, this.password);
};

module.exports = mongoose.model('User', UserSchema);
```

#### 3. **Modelo de Chamado (`models/Ticket.js`)**
```javascript
const mongoose = require('mongoose');

const TicketSchema = new mongoose.Schema({
    title: { type: String, required: true },
    description: { type: String, required: true },
    status: { type: String, enum: ['open', 'in progress', 'closed'], default: 'open' },
    assignedTo: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
    createdAt: { type: Date, default: Date.now },
    clientId: { type: mongoose.Schema.Types.ObjectId, ref: 'User' }
});

module.exports = mongoose.model('Ticket', TicketSchema);
```

#### 4. **Rota de Autenticação (`routes/auth.js`)**
```javascript
const express = require('express');
const User = require('../models/User');
const jwt = require('jsonwebtoken');

const router = express.Router();

router.post('/register', async (req, res) => {
    const { username, password, role } = req.body;
    const user = new User({ username, password, role });
    await user.save();
    res.status(201).json({ message: 'Usuário criado com sucesso' });
});

router.post('/login', async (req, res) => {
    const { username, password } = req.body;
    const user = await User.findOne({ username });
    if (user && await user.matchPassword(password)) {
        const token = jwt.sign({ id: user._id, role: user.role }, process.env.JWT_SECRET);
        return res.json({ token });
    }
    res.status(401).json({ message: 'Credenciais inválidas' });
});

module.exports = router;
```

#### 5. **Rota de Chamados (`routes/tickets.js`)**
```javascript
const express = require('express');
const Ticket = require('../models/Ticket');
const auth = require('../middleware/auth');

const router = express.Router();

router.use(auth);

router.post('/', async (req, res) => {
    const ticket = new Ticket({ ...req.body, clientId: req.user.id });
    await ticket.save();
    res.status(201).json(ticket);
});

router.get('/', async (req, res) => {
    const tickets = await Ticket.find().populate('clientId', 'username').populate('assignedTo', 'username');
    res.json(tickets);
});

// Outras rotas relacionadas a chamados podem ser adicionadas...

module.exports = router;
```

#### 6. **Middleware de Autenticação (`middleware/auth.js`)**
```javascript
const jwt = require('jsonwebtoken');

const auth = (req, res, next) => {
    const token = req.header('Authorization');
    if (!token) return res.status(401).json({ message: 'Acesso negado' });

    try {
        const decoded = jwt.verify(token, process.env.JWT_SECRET);
        req.user = decoded;
        next();
    } catch (error) {
        res.status(400).json({ message: 'Token inválido' });
    }
};

module.exports = auth;
```

#### 7. **Início do Servidor (`server.js`)**
```javascript
const express = require('express');
const connectDB = require('./config/db');
const authRoutes = require('./routes/auth');
const ticketRoutes = require('./routes/tickets');
const cors = require('cors');
const dotenv = require('dotenv');

dotenv.config();
connectDB();

const app = express();
app.use(cors());
app.use(express.json());

app.use('/api/auth', authRoutes);
app.use('/api/tickets', ticketRoutes);

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
    console.log(`Servidor rodando na porta ${PORT}`);
});
```

### Front-End

#### 1. **Configuração Inicial com React**
Utilize `create-react-app` para iniciar seu projeto:

```bash
npx create-react-app frontend
cd frontend
npm install axios
```

#### 2. **Configuração do Axios para Chamadas de API (`src/api.js`)**
```javascript
import axios from 'axios';

const api = axios.create({
    baseURL: 'http://localhost:5000/api',
});

export const registerUser = (data) => api.post('/auth/register', data);
export const loginUser = (data) => api.post('/auth/login', data);
export const createTicket = (data, token) => api.post('/tickets', data, { headers: { Authorization: token } });
export const getTickets = (token) => api.get('/tickets', { headers: { Authorization: token } });
```

#### 3. **Componentes de Painel (Exemplo com Clientes)**
```javascript
// src/components/ClientPanel.js
import React, { useState, useEffect } from 'react';
import { getTickets, createTicket } from '../api';

const ClientPanel = ({ token }) => {
    const [tickets, setTickets] = useState([]);
    const [newTicket, setNewTicket] = useState({ title: '', description: '' });

    useEffect(() => {
        const fetchTickets = async () => {
            const response = await getTickets(token);
            setTickets(response.data);
        };
        fetchTickets();
    }, [token]);

    const handleSubmit = async (e) => {
        e.preventDefault();
        await createTicket(newTicket, token);
        setNewTicket({ title: '', description: '' });
        // Re-fetch tickets logic here
    };

    return (
        <div>
            <h2>Painel do Cliente</h2>
            <form onSubmit={handleSubmit}>
                <input type="text" placeholder="Título" value={newTicket.title} onChange={(e) => setNewTicket({ ...newTicket, title: e.target.value })} />
                <textarea placeholder="Descrição" value={newTicket.description} onChange={(e) => setNewTicket({ ...newTicket, description: e.target.value })}></textarea>
                <button type="submit">Criar Chamado</button>
            </form>
            <ul>
                {tickets.map(ticket => (
                    <li key={ticket._id}>{ticket.title}: {ticket.status}</li>
                ))}
            </ul>
        </div>
    );
};

export default ClientPanel;
```

#### 4. **App Principal (`src/App.js`)**
```javascript
import React from 'react';
import ClientPanel from './components/ClientPanel';

const App = () => {
    const token = "TOKEN_USUARIO"; // Aqui você pode gerenciar o token de autenticação

    return (
        <div className="App">
            <h1>Gerenciamento de Chamados</h1>
            <ClientPanel token={token} />
            {/* Adicione aqui os componentes do painel do Administrador e do Técnico */}
        </div>
    );
};

export default App;
```

### Conclusão

Esse guia fornece uma estrutura básica para um Sistema de Gerenciamento de Chamados. Você pode expandir adicionando mais funcionalidades, como edição e exclusão de chamados, notificações em tempo real, ou uma interface mais rica. A implementação de testes automatizados e otimizações de performance também é recomendável.

### Próximos Passos
- Implementar um gerenciamento de usuários mais robusto (como redefinição de senhas).
- Adicionar segurança adicional, como rate limiting.
- Criar uma interface de administrador para visualizar e gerenciar todos os chamados.
