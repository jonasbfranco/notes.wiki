# Configuração do meu VSCode

### As extensões mais importantes são:

1. Prisma [baixe clicando aqui!](https://marketplace.visualstudio.com/items?itemName=Prisma.prisma)
2. Tailwind CSS IntelliSense [baixe clicando aqui!](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)
3. PostCSS Language Support [baixe clicando aqui!](https://marketplace.visualstudio.com/items?itemName=csstools.postcss)
4. REST Client [baixe clicando aqui!](https://marketplace.visualstudio.com/items?itemName=humao.rest-client)
5. DotENV [baixe clicando aqui!](https://marketplace.visualstudio.com/items?itemName=mikestead.dotenv)




### As extensões de Tema e Icone:

1. One Dark Pro [baixe clicando aqui!](https://marketplace.visualstudio.com/items?itemName=zhuangtongfa.material-theme)
2. Material Icon Theme [baixe clicando aqui!](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme)

##### Obs: Eu uso o tema One Dark Pro Flat




### Estas são todas as extensões que eu uso:

<div align="">
<img src="https://github.com/jonasbfranco/notes/blob/main/img/1.png" width="380" height="" />
<img src="https://github.com/jonasbfranco/notes/blob/main/img/2.png" width="380" height="" />
<img src="https://github.com/jonasbfranco/notes/blob/main/img/3.png" width="380" height="" />
<img src="https://github.com/jonasbfranco/notes/blob/main/img/4.png" width="380" height="" />
<img src="https://github.com/jonasbfranco/notes/blob/main/img/5.png" width="380" height="" />
</div>




### Uso a fonte FiraCode Nerd Font
[Baixe a fonte clicando aqui!](https://github.com/ryanoasis/nerd-fonts/releases/download/v3.3.0/FiraCode.zip)




### Minhas configurações:

```json
{
    //---------- Aplica linhas verticais para lembrar de quebrar a linha em códigos muito grandes
    "editor.rulers": [
        {
            "column": 80,
            "color": "#eeeeee11"
        },
        {
            "column": 120,
            "color": "#99ffff10"
        }
    ],

    //---------- Tema dos icones
    "workbench.iconTheme": "material-icon-theme",

    //---------- Tema do VSCode
    "workbench.colorTheme": "One Dark Pro Flat",

    //---------- Desabilitar pastas compactas
    "explorer.compactFolders": false,

    //---------- Aplica um sinal visual na esquerda da linha selecionada
    "editor.renderLineHighlight": "gutter",

    //---------- Controla tamnaho da fonte
    "editor.fontSize": 14,

    //---------- Controla a famila da fonte
    "editor.fontFamily": "FiraCode Nerd Font",
    // "editor.fontFamily": "Fantasque Sans Mono Regular Nerd Font Complete",
    // "editor.fontFamily": "Dank Mono",
    //"editor.fontFamily": "DejaVu Sans Oblique, Dank Mono, Cascadia Code, Fira Code Light",

    //---------- Habilita ligatures (simbolos)
    "editor.fontLigatures": true,

    // ---------- Peso da fonte
    "editor.fontWeight": "500", // Medium
    //"editor.fontWeight": "300", // Light
    //"editor.fontWeight": "400", // Regular
    //"editor.fontWeight": "600", // Bold

    //---------- Aumenta a fonte do terminal
    "terminal.integrated.fontSize": 13,

    //---------- Abrir sema a tela de boas vindas
    "workbench.startupEditor": "newUntitledFile",

    //---------- Habilita autocomplete IA
    "tabnine.experimentalAutoImports": true,
    "workbench.settings.applyToAllProfiles": [
        "vsintellicode.python.completionsEnabled"
    ],

    "editor.semanticHighlighting.enabled": false,
    "python.languageServer": "Pylance",
    "jupyter.interactiveWindow.textEditor.normalizeSelection": true,

    //---------- Tema do VScode
    // "workbench.colorTheme": "Catppuccin Mocha",

    //---------- Tema dos icones da lateral do VSCODE
    "workbench.productIconTheme": "fluent-icons",

    //---------- Cor na abertura e fechamento das tags () {} etc
    "editor.guides.bracketPairs": "active",

    //---------- ????????
    "explorer.fileNesting.patterns": {
        "*.ts": "${capture}.js",
        "*.js": "${capture}.js.map, ${capture}.min.js, ${capture}.d.ts",
        "*.jsx": "${capture}.js",
        "*.tsx": "${capture}.ts",
        "tsconfig.json": "tsconfig.*.json",
        "package.json": "package-lock.json, yarn.lock, pnpm-lock.yaml, bun.lockb",
        "*.sqlite": "${capture}.${extname}-*",
        "*.db": "${capture}.${extname}-*",
        "*.sqlite3": "${capture}.${extname}-*",
        "*.db3": "${capture}.${extname}-*",
        "*.sdb": "${capture}.${extname}-*",
        "*.s3db": "${capture}.${extname}-*"
    },

    //---------- Configurações do Prettier
    "editor.formatOnSave": true,

    "[javascript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },

    "[javascriptreact]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },

    "[typescript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },

    "[typescriptreact]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },

    "[json]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "prettier.tabWidth": 4,
    "excalidraw.theme": "dark",
    "database-client.autoSync": true,
    "files.autoSave": "afterDelay",
    "editor.minimap.enabled": false,
}
```

