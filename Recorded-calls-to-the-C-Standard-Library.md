Here's the current status of our recording of calls to the C Standard Library. All the functions that are ~~struck out~~ are recording correctly.

### stdlib.h

* ~~atof~~
* ~~atoi~~
* ~~atol~~
* strtod : Must check if non-NULL endptr is valid.
* strtol : Must check if non-NULL endptr is valid.
* strtoul : Must check if non-NULL endptr is valid.
* ~~calloc~~
* ~~free~~
* ~~malloc~~
* ~~realloc~~
* abort
* atexit
* exit
* ~~getenv~~ : May need to remove existing state.
* ~~system~~
* bsearch
* qsort
* abs
* div
* labs
* ldiv
* rand
* srand
* mblen
* mbstowcs
* mbtowc
* wcstombs
* wctomb


### string.h

* ~~memchr~~
* ~~memcmp~~
* ~~memcpy~~
* ~~memmove~~
* ~~memset~~
* ~~strcat~~
* ~~strncat~~
* ~~strchr~~
* ~~strcmp~~
* ~~strncmp~~
* ~~strcoll~~
* ~~strcpy~~
* ~~strncpy~~
* ~~strcpsn~~
* ~~strerror~~ : May need to remove existing state.
* ~~strlen~~
* ~~strpbrk~~
* ~~strrchr~~
* ~~strspn~~
* ~~strstr~~
* strtok
* strxfrm