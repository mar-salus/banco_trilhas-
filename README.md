import Foundation

// Estrutura da Conta
struct Conta {
    var numero: Int
    var titular: String
    var senha: String
    var saldo: Double
    var isAdmin: Bool
}

// Função para criar conta
func criarConta(contas: inout [Conta]) {
    print("Número da conta:")
    guard let numStr = readLine(), let numero = Int(numStr) else { return }

    print("Nome do titular:")
    let titular = readLine() ?? ""

    print("Senha:")
    let senha = readLine() ?? ""

    print("Saldo inicial:")
    guard let saldoStr = readLine(), let saldo = Double(saldoStr) else { return }

    let novaConta = Conta(numero: numero, titular: titular, senha: senha, saldo: saldo, isAdmin: false)
    contas.append(novaConta)

    print("Conta criada com sucesso!\n")
}

// Função de login
func login(contas: [Conta]) -> Int? {
    print("Número da conta:")
    guard let numStr = readLine(), let numero = Int(numStr) else { return nil }

    print("Senha:")
    let senha = readLine() ?? ""

    for (index, conta) in contas.enumerated() {
        if conta.numero == numero && conta.senha == senha {
            return index
        }
    }

    print("Credenciais inválidas!\n")
    return nil
}

// Ver dados
func verDados(conta: Conta) {
    print("Titular: \(conta.titular)")
    print("Número: \(conta.numero)")
    print("Saldo: \(conta.saldo)\n")
}

// Depositar
func depositar(contas: inout [Conta], index: Int) {
    print("Valor para depósito:")
    guard let valorStr = readLine(), let valor = Double(valorStr) else { return }

    contas[index].saldo += valor
    print("Depósito realizado!\n")
}

// Transferir
func transferir(contas: inout [Conta], index: Int) {
    print("Conta destino:")
    guard let destStr = readLine(), let destino = Int(destStr) else { return }

    print("Valor:")
    guard let valorStr = readLine(), let valor = Double(valorStr) else { return }

    for i in 0..<contas.count {
        if contas[i].numero == destino {
            if contas[index].saldo >= valor {
                contas[index].saldo -= valor
                contas[i].saldo += valor
                print("Transferência realizada!\n")
            } else {
                print("Saldo insuficiente!\n")
            }
            return
        }
    }

    print("Conta destino não encontrada!\n")
}

// Alterar senha (extra)
func alterarSenha(contas: inout [Conta], index: Int) {
    print("Nova senha:")
    let nova = readLine() ?? ""
    contas[index].senha = nova
    print("Senha alterada!\n")
}

// Admin - listar contas
func listarContas(contas: [Conta]) {
    for conta in contas {
        print("\(conta.numero) - \(conta.titular) - Saldo: \(conta.saldo)")
    }
    print("")
}

// Admin - remover conta
func removerConta(contas: inout [Conta], adminIndex: Int) {
    print("Número da conta para remover:")
    guard let numStr = readLine(), let numero = Int(numStr) else { return }

    for i in 0..<contas.count {
        if contas[i].numero == numero {
            if i == adminIndex {
                print("Não pode remover o admin!\n")
                return
            }
            contas.remove(at: i)
            print("Conta removida!\n")
            return
        }
    }

    print("Conta não encontrada!\n")
}

// ================= PROGRAMA PRINCIPAL =================

var contas: [Conta] = [
    Conta(numero: 0, titular: "Admin", senha: "admin", saldo: 0, isAdmin: true)
]

var rodando = true

while rodando {
    print("1 - Criar Conta")
    print("2 - Login")
    print("3 - Sair")

    let opcao = readLine()

    switch opcao {
    case "1":
        criarConta(contas: &contas)

    case "2":
        if let index = login(contas: contas) {
            if contas[index].isAdmin {
                // MENU ADMIN
                var logado = true
                while logado {
                    print("1 - Listar Contas")
                    print("2 - Remover Conta")
                    print("3 - Logout")

                    let op = readLine()

                    switch op {
                    case "1": listarContas(contas: contas)
                    case "2": removerConta(contas: &contas, adminIndex: index)
                    case "3": logado = false
                    default: print("Opção inválida")
                    }
                }
            } else {
                // MENU USUÁRIO
                var logado = true
                while logado {
                    print("1 - Ver Dados")
                    print("2 - Depositar")
                    print("3 - Transferir")
                    print("4 - Alterar Senha")
                    print("5 - Logout")

                    let op = readLine()

                    switch op {
                    case "1": verDados(conta: contas[index])
                    case "2": depositar(contas: &contas, index: index)
                    case "3": transferir(contas: &contas, index: index)
                    case "4": alterarSenha(contas: &contas, index: index)
                    case "5": logado = false
                    default: print("Opção inválida")
                    }
                }
            }
        }

    case "3":
        rodando = false

    default:
        print("Opção inválida\n")
    }
}

print("Programa encerrado.")
