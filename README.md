# aimlpr_for_sitians
# PR4: Rule-Based Expert System
# Forward Chaining and Backward Chaining


# Knowledge Base (Rules)

rules = [
    (["fever", "cough"], "flu"),
    (["flu", "body_pain"], "viral_infection"),
    (["headache", "fever"], "dengue"),
    (["viral_infection"], "consult_doctor")
]


# FORWARD CHAINING

def forward_chaining(facts, rules):

    inferred = set(facts)

    while True:

        new_fact = False

        for conditions, conclusion in rules:

            if all(condition in inferred for condition in conditions):

                if conclusion not in inferred:

                    inferred.add(conclusion)

                    print("Inferred:", conclusion)

                    new_fact = True

        if not new_fact:
            break

    return inferred


# BACKWARD CHAINING

def backward_chaining(goal, facts, rules, visited=None):

    if goal in facts:
        return True

    if visited is None:
        visited = set()

    if goal in visited:
        return False

    visited = visited | {goal}

    for conditions, conclusion in rules:

        if conclusion == goal:

            if all(
                backward_chaining(condition, facts, rules, visited)
                for condition in conditions
            ):
                return True

    return False


# MAIN PROGRAM

facts = {
    "fever",
    "cough",
    "body_pain"
}

print("Initial Facts:", facts)


# Forward Chaining

print("\n----- Forward Chaining -----")

result = forward_chaining(facts, rules)

print("\nFinal Knowledge Base:")
print(result)


# Backward Chaining

goal = "consult_doctor"

print("\n----- Backward Chaining -----")

print("Goal:", goal)

if backward_chaining(goal, facts, rules):

    print("Goal achieved:", goal)

else:

    print("Goal cannot be achieved.")
