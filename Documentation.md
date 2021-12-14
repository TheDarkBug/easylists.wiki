# Documentation
## `namespace els`
This is the namespace of the library, it stands for "<b>E</b>asy <b>L</b>ist<b>s</b>". To use every function or type of the library you need to specify that you are using this namespace, just like you do with `std`:
```cpp
using namespace els; // I do not recommend this, but if you want to do it, you can
els::create_list(n); // if you do not "use the namespace" you need to specify it on every function call
```
## `List`
`List` is the main type that this library uses. It is a `struct list_s` that has a constructor that initializes everything as `0` (or `NULL` for pointers), `int value` and a `struct list_s* next` pointer to the next node of the list. The fields of the struct are hidden from the user, but you can access them with some functions.

## `List* create_list(int value)`
Returns a List pointer with the value defined by the user and the `next` pointer set to NULL.

## `void destroy_list(List** list)`
Sets all the elements of a list to `NULL`, takes as input a pointer to the head of the list.

## `int get_value(List* element)`
Returns the value of an element, takes as input an element (not the head) of a list.

## `void set_value(List* element, int value)`
Sets the value of an element of a list, takes as input the element to edit and the new value.

## `List* get_element(List* list, int index)`
Returns a pointer to an element, takes as input the head of the list and the index of the element that you are looking for.

## `void append(List* list, int value)`
Adds a new element with the given value to the end of the list

## `void push(List** list, int value)`
Adds a new element with the given value to the start of the list

## `void insert(List* list, int value, int index)`
Inserts a new element with the given value at the given index

## `int find(List* list, int value)`
Finds the element using the given value

## `void remove_index(List* list, int index)`
Removes an element in the list at the given index

## `void find_remove(List** list, int value)`
Removes an element of the list that has the given value

## `void print_list(List* list)`
Prints the value of all the elements of the list

## `int get_list_size(List* list)`
Returns list size of a list