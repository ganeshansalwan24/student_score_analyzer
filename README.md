# student_score_analyzer
A beginner Python program that uses a list and for loop to print quiz scores, calculate total, and compute average score.

# 1. Define a scores list containing 5 scores
scores = [85, 90, 78, 92, 88]

# 2. Initialize total
total = 0

# 3. Use a for loop to print all scores and calculate total
for score in scores:
    print("Score:", score)
    total += score

# 4. Display the total of the scores
print("Total:", total)

# 5. Display average score
average = total / len(scores)
print(f"Average: {average:.1f}")
