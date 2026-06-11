1.  Write a program to get the occurrence of each character in a string `"hello redone"`. Example:

    ```json
    {
      "h": 1,
      "e": 3,
      "l": 2,
      "o": 2,
      "r": 1,
      "d": 1,
      "n": 1
    }
    ```

2.  Use `ContextAPI` to render the next programming language when next button is clicked.  
    \*bonus: make the navigation cyclic. Clicking Next on the last item should return to the first item.

    ```tsx
    const languages = ["java", "Typescript", "python", "c#"];

    export default function App() {
      // TODO: Wrap the provider here
      return <LanguageSection />;
    }

    function LanguageSection() {
      return (
        <div>
          <h1>Programming Languages</h1>
          <h2>`My Favourite language: ${currentLanguage}`</h2>
          <button onClick={onNext}>Next</button>
        </div>
      );
    }
    ```

3.  You are given positive integers `n` and `m`. Define two integers as follows:

    ```
    num1: The sum of all integers in the range [1, n] (both inclusive) that are not divisible by m.

    num2: The sum of all integers in the range [1, n] (both inclusive) that are divisible by m.

    Return the integer num1 - num2.
    ```

    ```
    Test Case 1: n = 10, m = 3, output = 19

    Test Case 1: n = 5, m = 6, output = 15

    Test Case 1: n = 5, m = 1, output = -15
    ```

    ```
    Test Case 1 Explanation:

    In the given example，

    - Integers in the range [1, 10] that are not divisible by 3 are [1,2,4,5,7,8,10], num1 is the sum of those integers = 37.

    - Integers in the range [1, 10] that are divisible by 3 are [3,6,9], num2 is the sum of those integers = 18.

    We return 37 - 18 = 19 as the answer.
    ```

4.  Create the following [UI design](https://www.figma.com/community/file/1521850636801222788) with the following data. Filter out the data with invalid or missing id, sort the item by title.

    ```json
    [
      {
        "id": null,
        "title": "Lungo Coffee",
        "description": "Lorem ipsum dolor sit amet, consectetur adipisicing elit,",
        "price": 200
      },
      {
        "id": 2,
        "title": "Flat White",
        "description": "Lorem ipsum dolor sit amet, consectetur adipisicing elit,",
        "price": 200
      },
      {
        "title": "Americano",
        "description": "Lorem ipsum dolor sit amet, consectetur adipisicing elit,",
        "price": 200
      },
      {
        "id": 4,
        "title": "Espresso",
        "description": "Lorem ipsum dolor sit amet, consectetur adipisicing elit,",
        "price": 200
      },
      {
        "id": 5,
        "title": "Cappuccino",
        "description": "Lorem ipsum dolor sit amet, consectetur adipisicing elit,",
        "price": 200
      },
      {
        "id": 6,
        "title": "Macchiato",
        "description": "Lorem ipsum dolor sit amet, consectetur adipisicing elit,",
        "price": 200
      }
    ]
    ```

5.  A remote village in the mountains is difficult to access and has few inhabitants. Because of their long isolation, they have split into three groups with strange behaviour patterns. The truth tellers always tell the truth, the liars always lie, and the “mixers” sometimes tell the truth and sometimes lie. A hiker who has lost their way comes across three people sitting on a bench under the village’s linden tree. Each belongs to a different group. The first person claims, “I am not a truth teller.” The second person claims, “I am not a mixer.” And the third person says, “I am not a liar.” Which groups do the three people belong to?
