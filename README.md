# Number Range Summarizer

A Java 8 implementation of the `NumberRangeSummarizer` interface that parses comma-delimited numeric strings and summarises sequential numbers into compact hyphenated range representations.

## Example

* **Input:** `"1, 3, 6, 7, 8, 12, 13, 14, 15, 21, 22, 23, 24, 31"`
* **Output:** `"1, 3, 6-8, 12-15, 21-24, 31"`

## Architectural & Design Decisions

* Used Java 8 Streams (`filter`, `map`, `distinct`, `sorted`, `collect`), method references (`String::trim`, `this::parseToken`), and the Collections API for readable data transformations.
* Delimiters (`","`, `", "`, `"-"`) are defined as `private static final` constants at the class level for immutability, thread safety, and maintainability.
* Token parsing, error handling, and individual range formatting are encapsulated into private helper methods (`parseToken`, `formatRange`).
* **Complexity:** Parsing is O(n) - one pass over the tokens. Summarising is O(n log n) due to the sort, then a single O(n) pass to build the ranges. Space is O(n) overall.

## Assumptions & Edge Cases

The following assumptions were made upfront and are verified in the unit test suite:

1. Passing `null`, an empty string `""`, or whitespace `"   "` to `collect()` returns `Collections.emptyList()`. Passing `null` or an empty collection to `summarizeCollection()` returns an empty string `""`.
2. Arbitrary whitespace around numbers (`" 1 ,  3 , 6 "`) and empty tokens from consecutive commas (`"1,,,2,3"`) are removed automatically.
3. Any non-numeric or decimal token (e.g., `"abc"`, `"3.14"`) throws a descriptive `IllegalArgumentException` explaining the invalid value.
4. Input collections do not need to be pre-sorted. The summarizer sorts elements in ascending order prior to grouping.
5. Duplicate numbers (e.g., `[1, 1, 2, 2, 3]`) are removed so boundary pointers remain accurate, producing `"1-3"`.
6. Null elements inside input collections (`[1, null, 2, 3]`) are filtered out.
7. Ranges spanning negative numbers and crossing zero (e.g., `[-5, -4, -3, -1, 0, 1, 3]` returns `"-5--3, -1-1, 3"`) are supported.
8. Two-element consecutive sequences (e.g., `[1, 2, 5, 6]`) are summarised as ranges (`"1-2, 5-6"`).

## Project Structure

Implementation is in `NumberRangeSummarizerImpl.java` under `src/main` and tests are in `NumberRangeSummarizerTest.java` under `src/test`.

## Build and Test Instructions 

### Prerequisites
* Java Development Kit (JDK) version 8 or higher
* Apache Maven 3.6+

### Run Unit Tests
Execute the comprehensive test suite with:
```
mvn test
```
