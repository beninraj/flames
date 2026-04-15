name1 = input("Enter the first name:")
name2 = input("Enter the second name:")
if name1 =="" or name2 =="" :
    print("Enter the required name")
elif not name1.isalpha() or not name2.isalpha():
    print("No numericals and spaces are allowed")
else:
    names = (name1 + name2)
    names.lower()
    names.count('a')
    names.count('e')
    names.count('i')
    names.count('o')
    names.count('u')
    total_count=[names.count('a'),names.count('e'),names.count('i'),names.count('o'),names.count('u')]
    print(" Separate counts of letters:", total_count)
    while len(total_count) > 2:
        list_1 = []
        for i in range(len(total_count) - 1):
            list_1.append(total_count[i] + total_count[i + 1])
            list_2 = []
        for num in list_1:
            if num >= 10:
                for digit in str(num):
                    list_2.append(int(digit))
            else:
                list_2.append(num)
                total_count = list_2

    total_percent=int(str(total_count[0])+(str(total_count[1])))
    print("total percentage",total_percent,"%")