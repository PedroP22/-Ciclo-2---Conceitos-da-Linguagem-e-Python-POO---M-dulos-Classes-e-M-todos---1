dias = int(input("Digite a idade em dias: "))

anos = dias // 365
meses = (dias % 365) // 30
dias_restantes = (dias % 365) % 30

print(f"{anos} ano(s), {meses} mês(es), {dias_restantes} dia(s)")
