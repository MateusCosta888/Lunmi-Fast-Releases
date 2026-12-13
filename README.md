# Lunmi

A sua assistente de voz para o Windows.

## Baixar e instalar

1. Abra a página da versão mais recente (a que tem número de versão) e baixe `LunmiFast-<versão>-Setup.exe`. [Versões da Lunmi](https://github.com/MateusCosta888/Lunmi-Fast-Releases/releases)
2. Se quiser conferir o arquivo antes de abrir, abra o PowerShell na pasta onde fez o download. Troque `<versão>` pelo número que aparece no nome e compare o resultado com o SHA-256 publicado na página da versão.

   ```powershell
   Get-FileHash .\LunmiFast-<versão>-Setup.exe -Algorithm SHA256
   ```

3. Abra o instalador. Como ele ainda não tem certificado, o Windows pode mostrar o SmartScreen. Se você baixou o arquivo da página oficial, use **Mais informações → Executar assim mesmo**.

## Primeira abertura

A introdução guia você na configuração. Tenha à mão sua própria conta **Claude** (com Claude Code) ou **ChatGPT** (com Codex). Uma dessas contas é obrigatória.

Dá para usar só escrevendo. Para falar com a Lunmi, use uma chave do **Groq**, que tem plano grátis. Para ouvir a resposta, use uma chave da **ElevenLabs** ou do **Gemini**, ou escolha a voz **No seu PC**, que baixa cerca de 415 MB. Cada pessoa usa as próprias contas e chaves.

Por padrão, segure **Ctrl + Alt** para falar ou use **Ctrl + Alt + Espaço** para escrever. Você pode mudar os atalhos em **Ajustes → Geral**.

## Atualizar ou desinstalar

As atualizações chegam sozinhas. Quando uma estiver pronta, a Lunmi avisa “Tenho uma atualização pronta.” Escolha **Reiniciar agora** ou **Depois**.

Para remover a Lunmi, abra **Configurações do Windows → Aplicativos → Lunmi → Desinstalar**. A caixa **Apagar também as suas configurações, memória e chaves?** vem desmarcada. Marque-a se quiser apagar esses dados também.

## Se algo der errado

O registro do instalador fica em `%LOCALAPPDATA%\LunmiFast\logs\install.log`. Ao abrir uma issue, informe a versão, o que você estava fazendo e a mensagem que apareceu. [Problemas da Lunmi](https://github.com/MateusCosta888/Lunmi-Fast-Releases/issues)
