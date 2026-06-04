Comandos de execução:

      lr init 
        Se nenhum arquivo "lr" existir no diretório atual, o programa cria um para você.
      lr nome
        Se um arquivo "lr" existir no diretório atual, o programa inicia a execução no bloco "nome" ao invés de "main"
      lr
        Se um arquivo "lr" existir no diretório atual, o programa inicia a execução no bloco "main"
  

Estrutura de blocos:

    [nome do bloco]
      comando: argumento
      end

Comandos:
    
    goto: nome
        pula pra um bloco [nome]
    log: msg
        coloca uma mensagem "msg" no terminal
    silent: 1/0
        liga/desliga modo silencioso 
    
    
    
    time_start: nome
        inicia um cronometro "nome"
    time_declare: nome
        mostra o tempo atual do cronometro "nome"
    time_end: nome
        termina o cronometro "nome" e declara o tempo
    wait: tempo
        espera por tempo (ms)
    sleep:
        dorme até apertar enter
    
    
    
    run: cmd
        executa um comando
    task: cmd
        executa o comando e coloca inputs automaticamente e armazena a saida
    run_name: nome
        define o nome para a execucao do proximo programa
    new_input: input
        define um input que task colocará. A lista de inputs é limpa sempre que task é executado
    out_contains: string
        procura por uma string na saida do ultimo task
    
    
    
    path: caminho
        adiciona ao diretório de execução atual "caminho"
    path_abs: caminho
        muda o diretório de execução atual para "caminho"
    path_reset:
        reseta o diretório de execução atual
