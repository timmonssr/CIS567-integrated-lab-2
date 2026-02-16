# CIS567-integrated-lab-2
Week 7 Assignment - GitHub Lab Repository 2

user_input = input()

char, phrase = user_input.split(' ', 1)

count = phrase.count(char)

if count == 1:
    print(f"{count} {char}")
else:
    print(f"{count} {char}'s")
