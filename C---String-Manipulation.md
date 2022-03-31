### to upper/lower
* `std::transform(s.begin(), s.end(), s.begin(), ::toupper);`
* `std::transform(s.begin(), s.end(), s.begin(), ::tolower);`

### is number
```
bool isNumber(const string& str) {
    for (char const &c : str) {
        if (std::isdigit(c) == 0) return false;
    }
    return true;
}
```