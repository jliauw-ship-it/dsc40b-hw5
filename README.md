def mode(numbers):
    """
    Efficiently finds the mode of a list of numbers.
    """
    counts = {}
    best_number = None
    best_count = 0

    for num in numbers:
        if num not in counts:
            counts[num] = 0
        counts[num] += 1

        if counts[num] > best_count:
            best_count = counts[num]
            best_number = num

    return best_number
