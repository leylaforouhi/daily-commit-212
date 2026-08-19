def find_local_maximums(numbers):
    maximums = []

    for index in range(1, len(numbers) - 1):
        if numbers[index] >= numbers[index - 1] and numbers[index] >= numbers[index + 1]:
            maximums.append(numbers[index])

    return maximums


if __name__ == "__main__":
    values = [3, 8, 5, 12, 7, 10, 4]

    print(f"Numbers: {values}")
    print(f"Local maximums: {find_local_maximums(values)}")
