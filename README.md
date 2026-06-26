📦 Compactador de Pastas (Batch + 7-Zip)

Este script em Batch (.bat) automatiza a compactação de todas as pastas dentro de um diretório, gerando um arquivo `.zip` para cada pasta encontrada.

---

🚀 Funcionalidade

- Percorre todas as pastas do diretório atual
- Cria automaticamente um arquivo `.zip` para cada pasta
- Utiliza o 7-Zip como ferramenta de compressão

---

📋 Pré-requisitos

Antes de usar o script, certifique-se de que:

- O 7-Zip está instalado no seu computador  
- O caminho padrão do executável é:
```

C:\Program Files\7-Zip\7z.exe

```
> Caso esteja diferente, será necessário ajustar o script

---

⚙️ Como usar

1. Coloque o arquivo `.bat` dentro da pasta onde estão as pastas que deseja compactar
2. Dê duplo clique no arquivo para executar
3. Aguarde o processo finalizar

---

📝 Exemplo

Se você tiver:

```

📁 Projetos
├── 📁 Pasta1
├── 📁 Pasta2
└── 📁 Pasta3

```

Após executar o script, terá:

```

📁 Projetos
├── 📁 Pasta1
├── 📁 Pasta2
├── 📁 Pasta3
├── 📦 Pasta1.zip
├── 📦 Pasta2.zip
└── 📦 Pasta3.zip

````

⚠️ Observações

* O script não sobrescreve automaticamente arquivos sem interação (dependendo da configuração do 7-Zip)
* Funciona apenas em Windows
* Recomenda-se executar em diretórios organizados para evitar compactação indesejada

