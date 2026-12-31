# cursor-flow

Use o mouse, o teclado e a área de transferência de um Mac para controlar outro Mac, passando o cursor pela borda da tela. A ligação é pelo Bluetooth, com a rede local como reserva automática. Tudo vai cifrado de ponta a ponta.

Este repositório publica só os instaladores. O código-fonte é privado.

## Baixar

- **Última versão (sempre atual):** https://github.com/andersonflima/cursor-flow-releases/releases/latest/download/cursor-flow.dmg
- **Todas as versões:** https://github.com/andersonflima/cursor-flow-releases/releases
- **Pelo terminal, sem login:**

  ```sh
  curl -fL -o cursor-flow.dmg https://github.com/andersonflima/cursor-flow-releases/releases/latest/download/cursor-flow.dmg
  curl -fL https://github.com/andersonflima/cursor-flow-releases/releases/latest/download/SHA256SUMS
  shasum -a 256 cursor-flow.dmg
  ```

O `SHA256SUMS` lista a soma de cada arquivo; confira que a de `cursor-flow.dmg` é igual à do comando `shasum`.

O app é assinado com Developer ID e notarizado pela Apple: abre com duplo clique, sem aviso de desenvolvedor não identificado.

## Atualizações

A partir da **0.1.2** o app se atualiza sozinho: verifica ao abrir e a cada 24 h, avisa com um ponto no ícone da barra de menus, o item **Atualização disponível** no topo do menu e uma notificação (uma por versão), e só instala depois que você confirmar. Cada atualização é assinada (EdDSA) e conferida antes de instalar. A única conexão de rede para isso é a consulta HTTPS ao feed de versões; não há telemetria. Também há **Procurar atualizações…** no menu.

Quem está na **0.1.1** (ou antes) precisa atualizar **uma vez** manualmente: baixe o DMG acima. Atenção: a 0.1.0 não pareia com a 0.1.1 ou mais nova; atualize os dois Macs.

## Requisitos

- Dois Macs com macOS 13 ou mais novo (Apple Silicon ou Intel).
- Bluetooth ligado nos dois, ou os dois na mesma rede local (sem isolamento de clientes, comum em Wi-Fi de visitantes).

## Instalar

1. Abra o DMG e arraste **CursorFlow** para **Aplicativos**, **nos dois Macs**.
2. Abra o app. O ícone aparece na barra de menus (não há ícone no Dock).
3. No menu do ícone, seção **Permissões**, conceda nos dois Macs: **Acessibilidade**, **Monitoramento de Entrada** e **Bluetooth**. Se o macOS pedir, reabra o app depois de conceder. Na primeira conexão pela rede local o macOS também pede **Rede Local**: permita.
4. **Parear:** no Mac A, menu > **Parear este Mac (mostrar código)**. No Mac B, menu > **Parear digitando código…** e digite o código de 20 caracteres.
5. Em cada Mac, menu > **Posição do outro Mac**: escolha onde o outro está (os dois lados devem ser opostos).
6. **Testar:** leve o cursor até a borda da tela na direção do outro Mac, digite lá e copie um texto de um Mac para colar no outro.

## Tecla de emergência

**Control + Option + Shift + F11** devolve o controle ao Mac local na hora e solta teclas e botões presos. Perder a conexão faz o mesmo.

## Segurança

- Cifra no próprio app (ChaChaPoly) sobre qualquer ligação, com chaves por direção e rejeição de repetição. Quem não tem o código de pareamento não conecta.
- O código de pareamento é a chave permanente do par: não o fotografe nem compartilhe a tela enquanto ele aparece. Se suspeitar, use **Desfazer pareamento** nos dois Macs.
- Ainda sem sigilo adiante (forward secrecy): fica para uma versão seguinte.
- As atualizações são assinadas com uma chave EdDSA; o app só instala o que a chave pública embutida confirma.
- Teclas digitadas nunca são gravadas em log, arquivo ou telemetria.
- A área de transferência envia só texto (até 64 KB) e ignora o que os gerenciadores de senha marcam como sigiloso.

## Limites da v0.1.0

Só Mac com Mac. Sem transferência de arquivos, Windows ou Linux por enquanto. A ligação por Bluetooth foi verificada por testes automáticos e ainda não em muitos pares de Macs; se não conectar por Bluetooth, o app usa a rede local sozinho.
