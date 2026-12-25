# Data Structures and Algorithms Specialization

Personal study notes for the [Coursera Data Structures and Algorithms Specialization](https://www.coursera.org/specializations/data-structures-algorithms), created by the University of California San Diego and the Higher School of Economics.

The repository emphasizes conceptual understanding, formal definitions, example problems, and asymptotic analysis.

## Current Notes

| Course | Topics covered in the notes | File |
| :--- | :--- | :--- |
| [Algorithmic Toolbox](https://www.coursera.org/learn/algorithmic-toolbox) | Big-O, Big-Omega, and Big-Theta notation; asymptotic bounds; growth rates; polynomial examples | [Algorithmic Toolbox.md](./Algorithmic%20Toolbox.md) |

## Asymptotic Analysis

Asymptotic notation describes how an algorithm's running time or memory usage grows as the input size increases.

![Comparison of Big-O, Big-Omega, and Big-Theta bounds](./image.png)

| Notation | Meaning | Plain-language interpretation |
| :--- | :--- | :--- |
| $O(g(n))$ | Upper bound | The algorithm grows no faster than $g(n)$ |
| $\Omega(g(n))$ | Lower bound | The algorithm grows at least as fast as $g(n)$ |
| $\Theta(g(n))$ | Tight bound | The algorithm grows at the same rate as $g(n)$ |

For a useful implementation analysis, choose the tightest standard bound that describes the dominant term:

$$1 \prec \log n \prec n \prec n\log n \prec n^2 \prec n^3 \prec 2^n \prec n!$$

## Specialization Topics

The specialization is organized around building a strong foundation in algorithms and data structures:

1. **Algorithmic Toolbox** - Algorithm design, greedy algorithms, divide and conquer, and dynamic programming.
2. **Data Structures** - Arrays, linked lists, stacks, queues, trees, hash tables, and priority queues.
3. **Algorithms on Graphs** - Graph representations, traversal, shortest paths, and minimum spanning trees.
4. **Algorithms on Strings** - String matching, suffix structures, tries, and pattern algorithms.
5. **Advanced Algorithms and Complexity** - Flow algorithms, linear programming, NP-completeness, and advanced design techniques.
6. **Genome Assembly Algorithms** - Practical applications for assembling genomes from sequencing data.

## Suggested Study Workflow

1. Review the formal definition and the main idea.
2. Compare related concepts, such as $O$, $\Omega$, and $\Theta$.
3. Work through a concrete example and identify its dominant term.
4. Practice deriving the running time independently.
5. Revisit the notes after solving programming assignments.

## Study Resources

- [Course specialization](https://www.coursera.org/specializations/data-structures-algorithms)
- [Course link saved in the repository](./Data%20Structures%20and%20Algorithms%20%20%20Coursera.webloc)

## License

The repository containing these notes is available under the [MIT License](../LICENSE).
