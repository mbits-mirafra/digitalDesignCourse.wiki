## Definition

A Non-Deterministic Finite State Machine (NDFSM) is a 5-tuple (Q, Σ, δ, q0, F), where:

    Q is a finite set of states.
    Σ is a finite alphabet of input symbols.
    δ: Q × (Σ ∪ {ε}) → P(Q) is a transition function that maps a state and an input symbol (or ε) to a set of possible next states.
    q0 ∈ Q is the initial state.
    F ⊆ Q is a set of accepting/final states.

In an NDFSM, for each input symbol (or ε), there can be more than one possible transition from a given state. This means that the machine may have multiple next states for a given input symbol (or ε) in a given state. Epsilon (ε) is a special symbol used to denote an empty transition or a transition that occurs without any input.

Consider an example,
<p align="center"><img src="https://i2.wp.com/remoran.com/wp/wp-content/uploads/elevator-44012_1280.png" width="25%" height="25%">

Take the case of an elevator. If one were to enter an elevator at the ground floor and wished to go to the 5th floor, the elevator will go directly to the 5th floor. But if someone on floor 1-4 also wished to go to floor 5, the elevator would stop at that floor and then proceed to the 5th floor. The final state, i.e., 5th floor stays the same, but the path will change accordingly.

Consider another example given below to be the flow of a transcription tool like Google Voice Search. The sentence in phonetic is

<p align="center"><b>ˈflaɪɪŋ pleɪnz meɪks miː ˈhæpi.<b></p>

<p align="center"><img src="https://user-images.githubusercontent.com/67193041/226244799-6b1e42c1-df28-4358-a3e9-f7ac2478309c.gif">

The sentence can either be "_flying plains makes me happy_" or "_flying planes makes me happy_". Given the full context, "flying planes" makes more sense compared to "flying plains". This shows that NDFSMs are used where self-correction can be made with the help of constraints and that most importantly, they can have multiple paths to a final output.

## State Diagram Representation

<p align="center"><img src="https://user-images.githubusercontent.com/67193041/226248000-4bf61b86-0e08-4a95-b2e0-4e9ef6ffa681.gif">

In the given example, the input string "bd" leads to 2 different paths, i.e, "bƐd" and "bƐ".

<p align="center"><img src="https://user-images.githubusercontent.com/67193041/226247530-a1510000-c8dd-43ea-9347-2ee293039600.gif">

An NDFSM can also act like an DFSM like in the above example when the given input string "abcd" provides a defined path.
