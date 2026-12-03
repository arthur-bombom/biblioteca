
# Biblioteca Universitária: código TypeScript

Um arquivo por classe. Para rodar: `tsc` e depois `node index.js`.

### Emprestavel.ts

```typescript
export default interface Emprestavel {
    estaDisponivel(): boolean;
    marcarComoEmprestado(): void;
    marcarComoDevolvido(): void;
    prazoEmprestimoDias(): number;
}
```

### ItemAcervo.ts

```typescript
import Emprestavel from "./Emprestavel";

export default abstract class ItemAcervo implements Emprestavel {
    private codigo: string;
    private titulo: string;
    private disponivel: boolean;

    constructor(codigo: string, titulo: string) {
        this.codigo = codigo;
        this.titulo = titulo;
        this.disponivel = true;
    }

    public abstract prazoEmprestimoDias(): number;

    public estaDisponivel(): boolean {
        return this.disponivel;
    }

    public marcarComoEmprestado(): void {
        this.disponivel = false;
    }

    public marcarComoDevolvido(): void {
        this.disponivel = true;
    }

    public getCodigo(): string {
        return this.codigo;
    }

    public getTitulo(): string {
        return this.titulo;
    }
}
```

### Livro.ts

```typescript
import ItemAcervo from "./ItemAcervo";

export default class Livro extends ItemAcervo {
    private autor: string;

    constructor(codigo: string, titulo: string, autor: string) {
        super(codigo, titulo);
        this.autor = autor;
    }

    public prazoEmprestimoDias(): number {
        return 14;
    }

    public getAutor(): string {
        return this.autor;
    }
}
```

### DVD.ts

```typescript
import ItemAcervo from "./ItemAcervo";

export default class DVD extends ItemAcervo {
    private duracaoMin: number;

    constructor(codigo: string, titulo: string, duracaoMin: number) {
        super(codigo, titulo);
        this.duracaoMin = duracaoMin;
    }

    public prazoEmprestimoDias(): number {
        return 7;
    }

    public getDuracaoMin(): number {
        return this.duracaoMin;
    }
}
```

### Periodico.ts

```typescript
import ItemAcervo from "./ItemAcervo";

export default class Periodico extends ItemAcervo {
    private edicao: string;

    constructor(codigo: string, titulo: string, edicao: string) {
        super(codigo, titulo);
        this.edicao = edicao;
    }

    public prazoEmprestimoDias(): number {
        return 3;
    }

    public getEdicao(): string {
        return this.edicao;
    }
}
```

### Equipamento.ts

```typescript
import ItemAcervo from "./ItemAcervo";

export default class Equipamento extends ItemAcervo {
    private patrimonio: string;

    constructor(codigo: string, titulo: string, patrimonio: string) {
        super(codigo, titulo);
        this.patrimonio = patrimonio;
    }

    public prazoEmprestimoDias(): number {
        return 1;
    }

    public getPatrimonio(): string {
        return this.patrimonio;
    }
}
```

### Usuario.ts

```typescript
export default class Usuario {
    private matricula: string;
    private nome: string;
    private bloqueado: boolean;

    constructor(matricula: string, nome: string, bloqueado: boolean) {
        this.matricula = matricula;
        this.nome = nome;
        this.bloqueado = bloqueado;
    }

    public getMatricula(): string {
        return this.matricula;
    }

    public getNome(): string {
        return this.nome;
    }

    public isBloqueado(): boolean {
        return this.bloqueado;
    }

    public setBloqueado(bloqueado: boolean): void {
        this.bloqueado = bloqueado;
    }
}
```

### Emprestimo.ts

```typescript
import Usuario from "./Usuario";
import ItemAcervo from "./ItemAcervo";

export default class Emprestimo {
    private usuario: Usuario;
    private item: ItemAcervo;
    private dataEmprestimo: Date;
    private dataPrevistaDevolucao: Date;

    constructor(usuario: Usuario, item: ItemAcervo) {
        this.usuario = usuario;
        this.item = item;
        this.dataEmprestimo = new Date();
        this.dataPrevistaDevolucao = new Date();
        this.dataPrevistaDevolucao.setDate(this.dataEmprestimo.getDate() + item.prazoEmprestimoDias());
    }

    public getUsuario(): Usuario {
        return this.usuario;
    }

    public getItem(): ItemAcervo {
        return this.item;
    }

    public getDataEmprestimo(): Date {
        return this.dataEmprestimo;
    }

    public getDataPrevistaDevolucao(): Date {
        return this.dataPrevistaDevolucao;
    }
}
```

### BibliotecaException.ts

```typescript
export default class BibliotecaException extends Error {
    constructor(mensagem: string) {
        super(mensagem);
    }
}
```

### ItemIndisponivelException.ts

```typescript
import BibliotecaException from "./BibliotecaException";

export default class ItemIndisponivelException extends BibliotecaException {
    constructor(codigo: string) {
        super("Item " + codigo + " indisponível: já está emprestado");
    }
}
```

### UsuarioBloqueadoException.ts

```typescript
import BibliotecaException from "./BibliotecaException";

export default class UsuarioBloqueadoException extends BibliotecaException {
    constructor(matricula: string) {
        super("Usuário com matrícula " + matricula + " está bloqueado");
    }
}
```

### ItemNaoEncontradoException.ts

```typescript
import BibliotecaException from "./BibliotecaException";

export default class ItemNaoEncontradoException extends BibliotecaException {
    constructor(codigo: string) {
        super("Item com código " + codigo + " não encontrado");
    }
}
```

### UsuarioNaoEncontradoException.ts

```typescript
import BibliotecaException from "./BibliotecaException";

export default class UsuarioNaoEncontradoException extends BibliotecaException {
    constructor(matricula: string) {
        super("Usuário com matrícula " + matricula + " não encontrado");
    }
}
```

### Biblioteca.ts

```typescript
import Usuario from "./Usuario";
import ItemAcervo from "./ItemAcervo";
import Emprestimo from "./Emprestimo";
import BibliotecaException from "./BibliotecaException";
import ItemIndisponivelException from "./ItemIndisponivelException";
import UsuarioBloqueadoException from "./UsuarioBloqueadoException";
import ItemNaoEncontradoException from "./ItemNaoEncontradoException";
import UsuarioNaoEncontradoException from "./UsuarioNaoEncontradoException";

export default class Biblioteca {
    private usuarios: Usuario[];
    private itens: ItemAcervo[];
    private emprestimos: Emprestimo[];

    constructor() {
        this.usuarios = [];
        this.itens = [];
        this.emprestimos = [];
    }

    public cadastrarUsuario(usuario: Usuario): void {
        this.usuarios.push(usuario);
    }

    public cadastrarItem(item: ItemAcervo): void {
        this.itens.push(item);
    }

    public emprestar(matricula: string, codigo: string): Emprestimo {
        const usuario = this.usuarios.find(u => u.getMatricula() === matricula);
        if (usuario === undefined) {
            throw new UsuarioNaoEncontradoException(matricula);
        }
        const item = this.itens.find(i => i.getCodigo() === codigo);
        if (item === undefined) {
            throw new ItemNaoEncontradoException(codigo);
        }
        if (usuario.isBloqueado()) {
            throw new UsuarioBloqueadoException(matricula);
        }
        if (!item.estaDisponivel()) {
            throw new ItemIndisponivelException(codigo);
        }
        const emprestimo = new Emprestimo(usuario, item);
        item.marcarComoEmprestado();
        this.emprestimos.push(emprestimo);
        return emprestimo;
    }

    public devolver(codigo: string): void {
        const emprestimo = this.emprestimos.find(e => e.getItem().getCodigo() === codigo);
        if (emprestimo === undefined) {
            const existe = this.itens.find(i => i.getCodigo() === codigo);
            if (existe === undefined) {
                throw new ItemNaoEncontradoException(codigo);
            }
            throw new BibliotecaException("Item " + codigo + " não possui empréstimo ativo");
        }
        emprestimo.getItem().marcarComoDevolvido();
        this.emprestimos = this.emprestimos.filter(e => e !== emprestimo);
    }

    public itensDisponiveis(): ItemAcervo[] {
        return this.itens.filter(i => i.estaDisponivel());
    }
}
```

### index.ts

```typescript
import Biblioteca from "./Biblioteca";
import Usuario from "./Usuario";
import Livro from "./Livro";
import DVD from "./DVD";
import Periodico from "./Periodico";
import Equipamento from "./Equipamento";
import ItemIndisponivelException from "./ItemIndisponivelException";
import UsuarioBloqueadoException from "./UsuarioBloqueadoException";
import ItemNaoEncontradoException from "./ItemNaoEncontradoException";
import UsuarioNaoEncontradoException from "./UsuarioNaoEncontradoException";

const biblioteca = new Biblioteca();

// Usuários
biblioteca.cadastrarUsuario(new Usuario("2024-001", "Ana Souza", false));
biblioteca.cadastrarUsuario(new Usuario("2024-002", "Bruno Lima", false));
biblioteca.cadastrarUsuario(new Usuario("2024-003", "Carlos Dias", true));

// Itens: 2 livros, 2 periódicos, 2 DVDs, 2 equipamentos
biblioteca.cadastrarItem(new Livro("L001", "Clean Code", "Robert Martin"));
biblioteca.cadastrarItem(new Livro("L002", "Algoritmos", "Thomas Cormen"));
biblioteca.cadastrarItem(new Periodico("P001", "Revista Ciência Hoje", "Ed. 350"));
biblioteca.cadastrarItem(new Periodico("P002", "Revista Veja", "Ed. 2900"));
biblioteca.cadastrarItem(new DVD("D001", "Matrix", 136));
biblioteca.cadastrarItem(new DVD("D002", "Interestelar", 169));
biblioteca.cadastrarItem(new Equipamento("E001", "Calculadora HP 12C", "PAT-100"));
biblioteca.cadastrarItem(new Equipamento("E002", "Calculadora Científica", "PAT-101"));

function tentarEmprestar(matricula: string, codigo: string): void {
    try {
        const e = biblioteca.emprestar(matricula, codigo);
        console.log("OK: " + e.getUsuario().getNome() + " pegou \"" + e.getItem().getTitulo() +
            "\". Devolver até " + e.getDataPrevistaDevolucao().toLocaleDateString("pt-BR"));
    } catch (erro) {
        if (erro instanceof ItemIndisponivelException) {
            console.log("ERRO (item indisponível): " + erro.message);
        } else if (erro instanceof UsuarioBloqueadoException) {
            console.log("ERRO (usuário bloqueado): " + erro.message);
        } else if (erro instanceof ItemNaoEncontradoException) {
            console.log("ERRO (item não encontrado): " + erro.message);
        } else if (erro instanceof UsuarioNaoEncontradoException) {
            console.log("ERRO (usuário não encontrado): " + erro.message);
        } else {
            throw erro;
        }
    }
}

function tentarDevolver(codigo: string): void {
    try {
        biblioteca.devolver(codigo);
        console.log("OK: item " + codigo + " devolvido");
    } catch (erro) {
        if (erro instanceof ItemNaoEncontradoException) {
            console.log("ERRO (item não encontrado): " + erro.message);
        } else {
            throw erro;
        }
    }
}

console.log("--- 3 empréstimos com sucesso ---");
tentarEmprestar("2024-001", "L001");
tentarEmprestar("2024-002", "D001");
tentarEmprestar("2024-001", "E001");

console.log("--- Erros ---");
tentarEmprestar("2024-002", "L001");   // item indisponível
tentarEmprestar("2024-999", "L002");   // usuário não encontrado
tentarEmprestar("2024-003", "L002");   // usuário bloqueado
tentarEmprestar("2024-001", "X999");   // item não encontrado

console.log("--- 2 devoluções ---");
tentarDevolver("L001");
tentarDevolver("D001");
tentarDevolver("X999");                // item não encontrado

console.log("--- Itens disponíveis ---");
for (const item of biblioteca.itensDisponiveis()) {
    console.log(item.getCodigo() + " - " + item.getTitulo() + " (prazo: " + item.prazoEmprestimoDias() + " dias)");
}
```
