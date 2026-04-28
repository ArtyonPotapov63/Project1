# Project1
Мой проект / My project
# Программа для анализа  и нормализирования питаниячтобы оставатся в форме
print("Привет! Это программа для анализа твоего питания.")
print("Давай посчитаем калории и БЖУ за день!\n")

# Создаём словарь с продуктами и их питательной ценностью на 100 г
products = {
    "яблоко": {"calories": 52, "protein": 0.3, "fat": 0.2, "carbs": 14},
    "банан": {"calories": 89, "protein": 1.1, "fat": 0.3, "carbs": 23},
    "творог": {"calories": 120, "protein": 18, "fat": 5, "carbs": 3},
    "гречка": {"calories": 335, "protein": 13, "fat": 3, "carbs": 72},
    "куриная грудка": {"calories": 165, "protein": 31, "fat": 3.6, "carbs": 0},
    "хлеб": {"calories": 265, "protein": 8, "fat": 3, "carbs": 49}
}

# Переменные для подсчёта итогов
total_calories = 0
total_protein = 0
total_fat = 0
total_carbs = 0

print("Введи продукты, которые ты съел сегодня (введи 'стоп', чтобы закончить):")

while True:
    product_name = input("\nНазвание продукта: ").lower()
    if product_name == "стоп":
        break

    if product_name not in products:
        print("К сожалению, этого продукта нет в базе. Попробуй другой.")
        continue

    weight = float(input("Сколько граммов съел? "))

    # Считаем питательные вещества пропорционально весу
    factor = weight / 100
    product = products[product_name]

    total_calories += product["calories"] * factor
    total_protein += product["protein"] * factor
    total_fat += product["fat"] * factor
    total_carbs += product["carbs"] * factor

# Выводим итоги
print("\n" + "="*40)
print("РЕЗУЛЬТАТЫ АНАЛИЗА ПИТАНИЯ:")
print(f"Всего калорий: {total_calories:.1f} ккал")
print(f"Белки: {total_protein:.1f} г")
print(f"Жиры: {total_fat:.1f} г")
print(f"Углеводы: {total_carbs:.1f} г")

# Даём простую оценку
print("\nОЦЕНКА:")
if total_calories < 1500:
    print("Похоже, ты сегодня мало ел. Постарайся поесть побольше!")
elif total_calories > 2500:
    print("Ого, сегодня было много еды! Следи за калориями.")
else:
    print("Отличный баланс! Так держать!")

if total_protein < 50:
    print("Старайся есть больше белковой пищи (мясо, творог, яйца).")
