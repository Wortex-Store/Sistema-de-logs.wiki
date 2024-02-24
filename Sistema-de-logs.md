# Sistema de logs 

🔗 **Aqui você irá encontrar todas as exports disponíveis no sistema de logs!**


### wortex_logs

```lua

-- Apenas server-side

exports['wortex_log']:registerLog ( mensagem, nome_log ) -- enviar a mensagem que será registrada e em qual log (recomendo usar o nome do resource) 


-- Exemplo de uso:

addCommandHandler('kit', function (player)
    local nick = getPlayerName(player)
    exports['wortex_log']:registerLog ( nick.. ' usou o comando /kit!', getResourceName(getThisResource()) )
end)
```

