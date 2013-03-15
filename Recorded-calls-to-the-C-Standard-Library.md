Here's the current status of our recording of calls to the C Standard Library. All the functions that are ~~struck out~~ are error-checked and recorded correctly.

## fenv.h (6/6)

### Floating point environment. (6/6)
* ~~[fegetexceptflag](http://en.cppreference.com/w/c/numeric/fenv/feexceptflag)~~
* ~~[fesetexceptflag](http://en.cppreference.com/w/c/numeric/fenv/feexceptflag)~~
* ~~[fegetenv](http://en.cppreference.com/w/c/numeric/fenv/feenv)~~
* ~~[fesetenv](http://en.cppreference.com/w/c/numeric/fenv/feenv)~~
* ~~[feholdexcept](http://en.cppreference.com/w/c/numeric/fenv/feholdexcept)~~
* ~~[feupdateenv](http://en.cppreference.com/w/c/numeric/fenv/feupdateenv)~~


## locale.h (2/2)

### Localization support (2/2).
* ~~[setlocale](http://en.cppreference.com/w/c/locale/setlocale)~~
* ~~[localeconv](http://en.cppreference.com/w/c/locale/localeconv)~~


## stdatomic.h (0/26)

### Atomic operations. (0/26)
* [atomic_flag_test_and_set](http://en.cppreference.com/w/c/atomic/atomic_flag_test_and_set)
* [atomic_flag_test_and_set_explicit](http://en.cppreference.com/w/c/atomic/atomic_flag_test_and_set)
* [atomic_flag_clear](http://en.cppreference.com/w/c/atomic/atomic_flag_clear)
* [atomic_flag_clear_explicit](http://en.cppreference.com/w/c/atomic/atomic_flag_clear)
* [atomic_init](http://en.cppreference.com/w/c/atomic/atomic_init)
* [atomic_is_lock_free](http://en.cppreference.com/w/c/atomic/atomic_is_lock_free)
* [atomic_store](http://en.cppreference.com/w/c/atomic/atomic_store)
* [atomic_store_explicit](http://en.cppreference.com/w/c/atomic/atomic_store)
* [atomic_load](http://en.cppreference.com/w/c/atomic/atomic_load)
* [atomic_load_explicit](http://en.cppreference.com/w/c/atomic/atomic_load)
* [atomic_exchange](http://en.cppreference.com/w/c/atomic/atomic_exchange)
* [atomic_exchange_explicit](http://en.cppreference.com/w/c/atomic/atomic_exchange)
* [atomic_compare_exchange_strong](http://en.cppreference.com/w/c/atomic/atomic_compare_exchange)
* [atomic_compare_exchange_strong_explicit](http://en.cppreference.com/w/c/atomic/atomic_compare_exchange)
* [atomic_compare_exchange_weak](http://en.cppreference.com/w/c/atomic/atomic_compare_exchange)
* [atomic_compare_exchange_weak_explicit](http://en.cppreference.com/w/c/atomic/atomic_compare_exchange)
* [atomic_fetch_add](http://en.cppreference.com/w/c/atomic/atomic_fetch_add)
* [atomic_fetch_add_explicit](http://en.cppreference.com/w/c/atomic/atomic_fetch_add)
* [atomic_fetch_sub](http://en.cppreference.com/w/c/atomic/atomic_fetch_sub)
* [atomic_fetch_sub_explicit](http://en.cppreference.com/w/c/atomic/atomic_fetch_sub)
* [atomic_fetch_or](http://en.cppreference.com/w/c/atomic/atomic_fetch_or)
* [atomic_fetch_or_explicit](http://en.cppreference.com/w/c/atomic/atomic_fetch_or)
* [atomic_fetch_xor](http://en.cppreference.com/w/c/atomic/atomic_fetch_xor)
* [atomic_fetch_xor_explicit](http://en.cppreference.com/w/c/atomic/atomic_fetch_xor)
* [atomic_fetch_and](http://en.cppreference.com/w/c/atomic/atomic_fetch_and)
* [atomic_fetch_and_explicit](http://en.cppreference.com/w/c/atomic/atomic_fetch_and)


## stdio.h (33/47)

### File access. (5/7)
* ~~[fopen](http://en.cppreference.com/w/c/io/fopen)~~
* ~~[freopen](http://en.cppreference.com/w/c/io/freopen)~~
* ~~[fclose](http://en.cppreference.com/w/c/io/fclose)~~
* ~~[fflush](http://en.cppreference.com/w/c/io/fflush)~~
* ~~[fwide](http://en.cppreference.com/w/c/io/fwide)~~
* [setbuf](http://en.cppreference.com/w/c/io/setbuf)
* [setvbuf](http://en.cppreference.com/w/c/io/setvbuf)

### Direct input/output. (2/2)
* ~~[fread](http://en.cppreference.com/w/c/io/fread)~~ : TEST
* ~~[fwrite](http://en.cppreference.com/w/c/io/fwrite)~~ : TEST

### Unformatted input/output. (8/11)
* ~~[fgetc](http://en.cppreference.com/w/c/io/fgetc)~~
* [getc](http://en.cppreference.com/w/c/io/fgetc)
* ~~[fgets](http://en.cppreference.com/w/c/io/fgets)~~
* ~~[fputc](http://en.cppreference.com/w/c/io/fputc)~~
* [putc](http://en.cppreference.com/w/c/io/fputc)
* ~~[fputs](http://en.cppreference.com/w/c/io/fputs)~~
* ~~[getchar](http://en.cppreference.com/w/c/io/getchar)~~
* [gets](http://en.cppreference.com/w/c/io/gets)
* ~~[putchar](http://en.cppreference.com/w/c/io/putchar)~~
* ~~[puts](http://en.cppreference.com/w/c/io/puts)~~
* ~~[ungetc](http://en.cppreference.com/w/c/io/ungetc)~~

### Formatted input/output. (6/14)
* ~~[scanf](http://en.cppreference.com/w/c/io/fscanf)~~
* ~~[fscanf](http://en.cppreference.com/w/c/io/fscanf)~~
* ~~[sscanf](http://en.cppreference.com/w/c/io/sscanf)~~
* [vscanf](http://en.cppreference.com/w/c/io/vfscanf) : Need va_list inspection.
* [vfscanf](http://en.cppreference.com/w/c/io/vfscanf) : Need va_list inspection.
* [vsscanf](http://en.cppreference.com/w/c/io/vsscanf) : Need va_list inspection.
* ~~[printf](http://en.cppreference.com/w/c/io/fprintf)~~
* ~~[fprintf](http://en.cppreference.com/w/c/io/fprintf)~~
* [sprintf](http://en.cppreference.com/w/c/io/fprintf) : Partial.
* ~~[snprintf](http://en.cppreference.com/w/c/io/fprintf)~~
* [vprintf](http://en.cppreference.com/w/c/io/vfprintf) : Need va_list inspection.
* [vfprintf](http://en.cppreference.com/w/c/io/vfprintf) : Need va_list inspection.
* [vsprintf](http://en.cppreference.com/w/c/io/vfprintf) : Need va_list inspection.
* [vsnprintf](http://en.cppreference.com/w/c/io/vsnprintf) : Need va_list inspection.

### File positioning. (5/5)
* ~~[ftell](http://en.cppreference.com/w/c/io/ftell)~~
* ~~[fgetpos](http://en.cppreference.com/w/c/io/fgetpos)~~
* ~~[fseek](http://en.cppreference.com/w/c/io/fseek)~~
* ~~[fsetpos](http://en.cppreference.com/w/c/io/fsetpos)~~
* ~~[rewind](http://en.cppreference.com/w/c/io/rewind)~~

### Error handling. (4/4)
* ~~[clearerr](http://en.cppreference.com/w/c/io/clearerr)~~
* ~~[feof](http://en.cppreference.com/w/c/io/feof)~~
* ~~[ferror](http://en.cppreference.com/w/c/io/ferror)~~
* ~~[perror](http://en.cppreference.com/w/c/io/perror)~~

### Operations on files. (3/4)
* ~~[remove](http://en.cppreference.com/w/c/io/remove)~~
* ~~[rename](http://en.cppreference.com/w/c/io/rename)~~
* [tmpfile](http://en.cppreference.com/w/c/io/tmpfile)
* ~~[tmpnam](http://en.cppreference.com/w/c/io/tmpnam)~~


## stdlib.h (27/36)

### Null-terminated byte strings. (11/11)
* ~~[atof](http://en.cppreference.com/w/c/string/byte/atof)~~
* ~~[atoi](http://en.cppreference.com/w/c/string/byte/atoi)~~
* ~~[atol](http://en.cppreference.com/w/c/string/byte/atoi)~~
* ~~[atoll](http://en.cppreference.com/w/c/string/byte/atoi)~~
* ~~[strtol](http://en.cppreference.com/w/c/string/byte/strtol)~~
* ~~[strtoll](http://en.cppreference.com/w/c/string/byte/strtol)~~
* ~~[strtoul](http://en.cppreference.com/w/c/string/byte/strtoul)~~
* ~~[strtoull](http://en.cppreference.com/w/c/string/byte/strtoul)~~
* ~~[strtof](http://en.cppreference.com/w/c/string/byte/strtof)~~
* ~~[strtod](http://en.cppreference.com/w/c/string/byte/strtod)~~
* ~~[strtold](http://en.cppreference.com/w/c/string/byte/strtold)~~

### Multibyte/wide character conversions. (0/5)
* [mblen](http://en.cppreference.com/w/c/string/multibyte/mblen)
* [mbtowc](http://en.cppreference.com/w/c/string/multibyte/mbtowc)
* [wctomb](http://en.cppreference.com/w/c/string/multibyte/wctomb)
* [mbstowcs](http://en.cppreference.com/w/c/string/multibyte/mbstowcs)
* [wcstombs](http://en.cppreference.com/w/c/string/multibyte/wcstombs)

### Dynamic memory management. (4/4)
* ~~[calloc](http://en.cppreference.com/w/c/memory/calloc)~~
* ~~[free](http://en.cppreference.com/w/c/memory/free)~~
* ~~[malloc](http://en.cppreference.com/w/c/memory/malloc)~~
* ~~[realloc](http://en.cppreference.com/w/c/memory/realloc)~~

### Program termination. (6/6)
* ~~[abort](http://en.cppreference.com/w/c/program/abort)~~
* ~~[exit](http://en.cppreference.com/w/c/program/exit)~~
* ~~[quick_exit](http://en.cppreference.com/w/c/program/quick_exit)~~
* ~~[_Exit](http://en.cppreference.com/w/c/program/_Exit)~~
* ~~[atexit](http://en.cppreference.com/w/c/program/atexit)~~
* ~~[at_quick_exit](http://en.cppreference.com/w/c/program/at_quick_exit)~~

### Communicating with the environment. (2/2)
* ~~[system](http://en.cppreference.com/w/c/program/system)~~
* ~~[getenv](http://en.cppreference.com/w/c/program/getenv)~~ : May need to remove existing state.

### Signals. (0/2)
* [signal](http://en.cppreference.com/w/c/program/signal)
* [raise](http://en.cppreference.com/w/c/program/raise)

### Non-local jumps. (0/2)
* [setjmp](http://en.cppreference.com/w/c/program/setjmp)
* [longjmp](http://en.cppreference.com/w/c/program/longjmp)

### Pseudo-random number generation. (2/2)
* ~~[rand](http://en.cppreference.com/w/c/numeric/random/rand)~~ (no recording needed)
* ~~[srand](http://en.cppreference.com/w/c/numeric/random/srand)~~ (no recording needed)

### Algorithms. (2/2)
* ~~[qsort](http://en.cppreference.com/w/c/algorithm/qsort)~~
* ~~[bsearch](http://en.cppreference.com/w/c/algorithm/bsearch)~~


## string.h (22/22)

### String manipulation. (5/5)
* ~~[strcpy](http://en.cppreference.com/w/c/string/byte/strcpy)~~
* ~~[strncpy](http://en.cppreference.com/w/c/string/byte/strncpy)~~
* ~~[strcat](http://en.cppreference.com/w/c/string/byte/strcat)~~
* ~~[strncat](http://en.cppreference.com/w/c/string/byte/strncat)~~
* ~~[strxfrm](http://en.cppreference.com/w/c/string/byte/strxfrm)~~

### String examination. (11/11)
* ~~[strlen](http://en.cppreference.com/w/c/string/byte/strlen)~~
* ~~[strcmp](http://en.cppreference.com/w/c/string/byte/strcmp)~~
* ~~[strncmp](http://en.cppreference.com/w/c/string/byte/strncmp)~~
* ~~[strcoll](http://en.cppreference.com/w/c/string/byte/strcoll)~~
* ~~[strchr](http://en.cppreference.com/w/c/string/byte/strchr)~~
* ~~[strrchr](http://en.cppreference.com/w/c/string/byte/strrchr)~~
* ~~[strspn](http://en.cppreference.com/w/c/string/byte/strspn)~~
* ~~[strcspn](http://en.cppreference.com/w/c/string/byte/strcspn)~~
* ~~[strpbrk](http://en.cppreference.com/w/c/string/byte/strpbrk)~~
* ~~[strstr](http://en.cppreference.com/w/c/string/byte/strstr)~~
* ~~[strtok](http://en.cppreference.com/w/c/string/byte/strtok)~~

### Character array manipulation. (5/5)
* ~~[memchr](http://en.cppreference.com/w/c/string/byte/memchr)~~
* ~~[memcmp](http://en.cppreference.com/w/c/string/byte/memcmp)~~
* ~~[memcpy](http://en.cppreference.com/w/c/string/byte/memcpy)~~
* ~~[memmove](http://en.cppreference.com/w/c/string/byte/memmove)~~
* ~~[memset](http://en.cppreference.com/w/c/string/byte/memset)~~

### Miscellaneous. (1/1)
* ~~[strerror](http://en.cppreference.com/w/c/string/byte/strerror)~~ : May need to remove existing state.


## time.h (7/7)

### Time manipulation (1/1)
* ~~[time](http://en.cppreference.com/w/c/chrono/time)~~

### Format conversions (6/6)
* ~~[asctime](http://en.cppreference.com/w/c/chrono/asctime)~~
* ~~[ctime](http://en.cppreference.com/w/c/chrono/ctime)~~
* ~~[strftime](http://en.cppreference.com/w/c/chrono/strftime)~~
* ~~[gmtime](http://en.cppreference.com/w/c/chrono/gmtime)~~
* ~~[localtime](http://en.cppreference.com/w/c/chrono/localtime)~~
* ~~[mktime](http://en.cppreference.com/w/c/chrono/mktime)~~


## uchar.h

### Multibyte/wide character conversions.
* [mbrtoc16](http://en.cppreference.com/w/c/string/multibyte/mbrtoc16)
* [c16rtomb](http://en.cppreference.com/w/c/string/multibyte/c16rtomb)
* [mbrtoc32](http://en.cppreference.com/w/c/string/multibyte/mbrtoc32)
* [c32rtomb](http://en.cppreference.com/w/c/string/multibyte/c32rtomb)


## wchar.h

### Multibyte/wide character conversions.
* [mbsinit](http://en.cppreference.com/w/c/string/multibyte/mbsinit)
* [mbrlen](http://en.cppreference.com/w/c/string/multibyte/mbrlen)
* [mbrtowc](http://en.cppreference.com/w/c/string/multibyte/mbrtowc)
* [wcrtomb](http://en.cppreference.com/w/c/string/multibyte/wcrtomb)
* [mbsrtowcs](http://en.cppreference.com/w/c/string/multibyte/mbsrtowcs)
* [wcsrtombs](http://en.cppreference.com/w/c/string/multibyte/wcsrtombs)