## Assignment_4

## Task 1
the program is written for reading the lines sample.txt file one by one

## Code
'''with open('sample.txt') as f:
    line1=f.readline()
    line2=f.readline()
    print(f'Line 1: {line1}',end="")
    print(f'Line 2: {line2}')'''


## Task 2
This program is to write the initial content to the file and then appen the additional content

## Code
'''
# Step 1: Write to file
text_to_write = input("Enter text to write to the file: ")
with open("output.txt", "w") as file:
    file.write(text_to_write + "\n")
print("Data successfully written to output.txt.\n")

# Step 2: Append to file
text_to_append = input("Enter additional text to append: ")
with open("output.txt", "a") as file:
    file.write(text_to_append + "\n")
print("Data successfully appended.\n")

# Step 3: Read and display final content
print("Final content of output.txt:")
with open("output.txt", "r") as file:
    content = file.read()
print(content)
'''