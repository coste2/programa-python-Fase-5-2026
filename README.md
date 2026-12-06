# programa-python-Fase-5-2026
# Problema 2 - Banco de Problemas Fase 5
# [Nombre del producto, Categoría, Precio base]

productos = [
    ["Hamburguesa Especial", "Comidas", 25000],
    ["Pizza Familiar", "Comidas", 40000],
    ["Jugo Natural", "Bebidas", 12000],
    ["Gaseosa", "Bebidas", 6000],
    ["Helado Artesanal", "Postres", 15000],
    ["Café Premium", "Bebidas", 18000]
]

# Parámetros de la promoción
categoria_objetivo = "Bebidas"
umbral_precio = 10000

# Función para calcular precio final
def calcular_precio_final(categoria, precio_base):

    if categoria == categoria_objetivo and precio_base > umbral_precio:
        precio_final = precio_base - (precio_base * 0.15)
    else:
        precio_final = precio_base

    return precio_final


print("\nPROMOCIÓN DEL MENÚ")
print("-" * 60)

for producto in productos:

    nombre = producto[0]
    categoria = producto[1]
    precio_base = producto[2]

    precio_final = calcular_precio_final(categoria, precio_base)

    print(f"Producto: {nombre}")
    print(f"Precio base: ${precio_base:,.0f}")
    print(f"Precio final: ${precio_final:,.0f}")
    print("-" * 60)
