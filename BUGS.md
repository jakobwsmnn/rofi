# Potential Bugs Found in Rofi Codebase

## CRITICAL BUGS

### 1. NULL Pointer Dereference in SSH Mode (HIGH PRIORITY)
**File**: `source/modes/ssh.c:205-206`  
**Severity**: CRITICAL - Can cause segfault/crash

```c
char *strend = strchr(start, ']');
if (strend[1] == ':') {  // BUG: strend could be NULL!
    *strend = '\0';
```

**Issue**: `strchr()` returns NULL if the character ']' is not found, but the code immediately dereferences `strend[1]` without checking if `strend` is NULL first.

**Impact**: If a malformed SSH config entry contains '[' but no closing ']', this will cause a segmentation fault.

**Fix**: Add NULL check before dereferencing:
```c
char *strend = strchr(start, ']');
if (strend != NULL && strend[1] == ':') {
    *strend = '\0';
```

**Related Issue**: This might be connected to GitHub issue #2253 "[BUG] ssh mode crashes immediately"

---

### 2. Potential Division by Zero in Box Widget
**File**: `source/widgets/box.c:179` and `source/widgets/box.c:249`  
**Severity**: MEDIUM-HIGH - Can cause crash

```c
int expanding_widgets_size = (rem) / (expanding_widgets - index);
```

**Issue**: If `expanding_widgets == index`, this results in division by zero.

**Impact**: Program crash when certain widget layout conditions are met.

**Fix**: Add check before division:
```c
if (expanding_widgets - index <= 0) {
    continue; // or handle gracefully
}
int expanding_widgets_size = (rem) / (expanding_widgets - index);
```

---

## MEDIUM PRIORITY BUGS

### 3. Unchecked malloc/realloc in rofi.c
**File**: `source/rofi.c:871-878`  
**Severity**: MEDIUM - Memory allocation failure not handled

```c
msg = malloc(length * sizeof(char));
while ((i = fread(&msg[index], 1, 1024, stdin)) > 0) {
    index += i;
    length += i;
    if (length >= ROFI_MAX_DMENU_INPUT) {
        break;
    }
    msg = realloc(msg, length * sizeof(char));
}
```

**Issue**: Neither `malloc()` nor `realloc()` return values are checked for NULL. If allocation fails, the next line will crash.

**Fix**: Add NULL checks after allocation:
```c
msg = malloc(length * sizeof(char));
if (msg == NULL) {
    g_error("Failed to allocate memory for message");
    return;
}
// ... later ...
char *new_msg = realloc(msg, length * sizeof(char));
if (new_msg == NULL) {
    free(msg);
    g_error("Failed to reallocate memory");
    return;
}
msg = new_msg;
```

---

### 4. Potential Memory Leak in History Functions
**File**: `source/history.c:232-235`  
**Severity**: MEDIUM - Memory leak on allocation failure

```c
list = g_realloc(list, (length + 2) * sizeof(_element *));
list[length] = g_malloc(sizeof(_element));
// Copy name
if (list[length] != NULL) {
    list[length]->name = g_strdup(entry);
```

**Issue**: If `g_malloc()` returns NULL (which it shouldn't with glib, but the code checks for it), and later `g_strdup()` also fails, the partially allocated memory might leak.

**Note**: GLib's `g_malloc()` typically aborts on failure, but the code style suggests defensive programming would be better.

---

## LOW PRIORITY / CODE QUALITY ISSUES

### 5. Missing Error Handling for fclose()
**File**: Multiple locations in `source/history.c`  
**Severity**: LOW - Error not propagated

**Issue**: `fclose()` failures are logged but not propagated, which could mask underlying I/O errors.

**Files affected**:
- `source/history.c:213-215`
- Multiple other locations

**Recommendation**: Consider whether these errors should be propagated to the caller.

---

### 6. Static Variables (Potential Thread Safety Issues)
**File**: Multiple files  
**Severity**: LOW - Could cause issues if multi-threaded in future

**Locations with mutable static variables**:
- `source/theme.c:53` - `static disp_scale_func disp_scale = NULL;`
- `source/helper.c:60-65` - Multiple static matching method variables
- `source/xcb/display.c:114` - `static xcb_visualtype_t *root_visual = NULL;`
- `source/xcb/display.c:1558` - `static int error_trap_depth = 0;`
- `source/widgets/textbox.c:51-59` - Multiple static Pango contexts

**Issue**: These global statics could cause race conditions if rofi ever becomes multi-threaded.

**Recommendation**: Document thread-safety assumptions or add mutex protection if needed.

---

### 7. Potential Integer Overflow in Allocations
**File**: Multiple locations  
**Severity**: LOW - Unlikely but possible

**Example**: `source/rofi.c:871`
```c
msg = malloc(length * sizeof(char));
```

**Issue**: If `length` is very large (near SIZE_MAX), `length * sizeof(char)` could overflow.

**Recommendation**: Use `g_malloc0_n()` or similar safe allocation functions that check for overflow.

---

## BEGINNER-FRIENDLY BUG FIXES

Based on difficulty and impact, here are the recommended bugs to fix as a beginner:

### Easy to Medium:
1. **#1 - NULL pointer check in ssh.c** (CRITICAL, but simple fix - great first contribution!)
2. **#3 - Add malloc/realloc checks** (Important safety improvement)
3. **#5 - Improve error handling** (Good learning about proper error propagation)

### Medium:
4. **#2 - Division by zero in box.c** (Requires understanding widget layout logic)

### Advanced:
5. **#6 - Thread safety audit** (Requires architectural understanding)
6. **#7 - Integer overflow protection** (Requires deep understanding of memory allocation)

---

## Testing Recommendations

For bug fixes, especially #1 (SSH crash):

1. Create test cases with malformed input:
   - SSH config with '[hostname' but no closing ']'
   - Empty lines, truncated lines
   - Various malformed port specifications

2. For #2 (division by zero):
   - Test edge cases with zero expanding widgets
   - Test with single child widget
   - Test with all fixed-size widgets

3. For #3 (malloc failures):
   - Consider using fault injection to test allocation failure paths
   - Test with very large inputs

---

## Related GitHub Issues

Bugs found might be related to these open issues:
- **#2253**: ssh mode crashes immediately - Likely related to Bug #1
- **#2236**: Scrollbar behaves unexpectedly - Might be related to widget bugs
- **#2283**: Rofi is slow to appear when cold - Could be related to excessive allocations

---

## How to Contribute

1. Pick a bug (start with #1 - it's critical and simple!)
2. Write a test case that reproduces the issue
3. Implement the fix
4. Test thoroughly with edge cases
5. Submit a PR with:
   - Clear description of the bug
   - Explanation of the fix
   - Test results showing before/after behavior

Good luck! The SSH bug (#1) would be an excellent first contribution.
