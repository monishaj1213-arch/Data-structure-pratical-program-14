class Stack:
    def __init__(self):
        self.items = []

    def push(self, item):
        self.items.append(item)

    def pop(self):
        if not self.is_empty():
            return self.items.pop()
        return None

    def is_empty(self):
        return len(self.items) == 0

def evaluate_postfix(expression):
    stack = Stack()
    operators = {'+', '-', '*', '/'}

    for char in expression.split():
        if char in operators:
            operand2 = stack.pop()
            operand1 = stack.pop()
            result = eval(f"{operand1} {char} {operand2}")
            stack.push(result)
        else:
            stack.push(int(char))

    return stack.pop()

# Example usage
postfix_expression = "2 3 + 4 *"
result = evaluate_postfix(postfix_expression)
print(f"Result: {result}")  # Output: Result: 20# Data-structure-pratical-program-14
Data structure pratical program 14
