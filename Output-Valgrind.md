gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/1.in
==2762== Memcheck, a memory error detector
==2762== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2762== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2762== Command: ./main
==2762==
==2762== error calling PR_SET_PTRACER, vgdb might block
ev1
==2762==
==2762== HEAP SUMMARY:
==2762==     in use at exit: 0 bytes in 0 blocks
==2762==   total heap usage: 4 allocs, 4 frees, 8,240 bytes allocated
==2762==
==2762== All heap blocks were freed -- no leaks are possible
==2762==
==2762== For lists of detected and suppressed errors, rerun with: -s
==2762== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/2.in
==2763== Memcheck, a memory error detector
==2763== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2763== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2763== Command: ./main
==2763==
==2763== error calling PR_SET_PTRACER, vgdb might block
ev1
ev2
ev3
ev4
ev5
ev6
ev7
==2763==
==2763== HEAP SUMMARY:
==2763==     in use at exit: 0 bytes in 0 blocks
==2763==   total heap usage: 10 allocs, 10 frees, 8,384 bytes allocated
==2763==
==2763== All heap blocks were freed -- no leaks are possible
==2763==
==2763== For lists of detected and suppressed errors, rerun with: -s
==2763== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/3.in
==2764== Memcheck, a memory error detector
==2764== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2764== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2764== Command: ./main
==2764==
==2764== error calling PR_SET_PTRACER, vgdb might block
ev1
ev2
==2764==
==2764== HEAP SUMMARY:
==2764==     in use at exit: 0 bytes in 0 blocks
==2764==   total heap usage: 6 allocs, 6 frees, 8,288 bytes allocated
==2764==
==2764== All heap blocks were freed -- no leaks are possible
==2764==
==2764== For lists of detected and suppressed errors, rerun with: -s
==2764== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/4.in
==2765== Memcheck, a memory error detector
==2765== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2765== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2765== Command: ./main
==2765==
==2765== error calling PR_SET_PTRACER, vgdb might block
ev2
ev3
==2765==
==2765== HEAP SUMMARY:
==2765==     in use at exit: 0 bytes in 0 blocks
==2765==   total heap usage: 6 allocs, 6 frees, 8,288 bytes allocated
==2765==
==2765== All heap blocks were freed -- no leaks are possible
==2765==
==2765== For lists of detected and suppressed errors, rerun with: -s
==2765== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/5.in
==2766== Memcheck, a memory error detector
==2766== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2766== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2766== Command: ./main
==2766==
==2766== error calling PR_SET_PTRACER, vgdb might block
ev1
ev3
==2766==
==2766== HEAP SUMMARY:
==2766==     in use at exit: 0 bytes in 0 blocks
==2766==   total heap usage: 6 allocs, 6 frees, 8,288 bytes allocated
==2766==
==2766== All heap blocks were freed -- no leaks are possible
==2766==
==2766== For lists of detected and suppressed errors, rerun with: -s
==2766== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/6.in
==2767== Memcheck, a memory error detector
==2767== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2767== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2767== Command: ./main
==2767==
==2767== error calling PR_SET_PTRACER, vgdb might block
ev1
ev2
ev3
empty
ev1
==2767==
==2767== HEAP SUMMARY:
==2767==     in use at exit: 0 bytes in 0 blocks
==2767==   total heap usage: 7 allocs, 7 frees, 8,312 bytes allocated
==2767==
==2767== All heap blocks were freed -- no leaks are possible
==2767==
==2767== For lists of detected and suppressed errors, rerun with: -s
==2767== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/7.in
==2768== Memcheck, a memory error detector
==2768== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2768== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2768== Command: ./main
==2768==
==2768== error calling PR_SET_PTRACER, vgdb might block
empty
==2768==
==2768== HEAP SUMMARY:
==2768==     in use at exit: 0 bytes in 0 blocks
==2768==   total heap usage: 3 allocs, 3 frees, 8,216 bytes allocated
==2768==
==2768== All heap blocks were freed -- no leaks are possible
==2768==
==2768== For lists of detected and suppressed errors, rerun with: -s
==2768== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/8.in
==2769== Memcheck, a memory error detector
==2769== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2769== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2769== Command: ./main
==2769==
==2769== error calling PR_SET_PTRACER, vgdb might block
empty
==2769==
==2769== HEAP SUMMARY:
==2769==     in use at exit: 0 bytes in 0 blocks
==2769==   total heap usage: 3 allocs, 3 frees, 8,216 bytes allocated
==2769==
==2769== All heap blocks were freed -- no leaks are possible
==2769==
==2769== For lists of detected and suppressed errors, rerun with: -s
==2769== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/9.in
==2770== Memcheck, a memory error detector
==2770== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2770== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2770== Command: ./main
==2770==
==2770== error calling PR_SET_PTRACER, vgdb might block
ev1
ev2
ev3
ev4
==2770==
==2770== HEAP SUMMARY:
==2770==     in use at exit: 0 bytes in 0 blocks
==2770==   total heap usage: 7 allocs, 7 frees, 8,312 bytes allocated
==2770==
==2770== All heap blocks were freed -- no leaks are possible
==2770==
==2770== For lists of detected and suppressed errors, rerun with: -s
==2770== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/10.in
==2771== Memcheck, a memory error detector
==2771== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2771== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2771== Command: ./main
==2771==
==2771== error calling PR_SET_PTRACER, vgdb might block
ev1
ev2
ev3
ev4
ev5
ev6
ev7
ev8
ev3
==2771==
==2771== HEAP SUMMARY:
==2771==     in use at exit: 0 bytes in 0 blocks
==2771==   total heap usage: 11 allocs, 11 frees, 8,408 bytes allocated
==2771==
==2771== All heap blocks were freed -- no leaks are possible
==2771==
==2771== For lists of detected and suppressed errors, rerun with: -s
==2771== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/11.in
==2772== Memcheck, a memory error detector
==2772== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2772== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2772== Command: ./main
==2772==
==2772== error calling PR_SET_PTRACER, vgdb might block
ev1
ev2
ev3
ev4
ev5
ev6
ev7
ev8
NULL
==2772==
==2772== HEAP SUMMARY:
==2772==     in use at exit: 0 bytes in 0 blocks
==2772==   total heap usage: 11 allocs, 11 frees, 8,408 bytes allocated
==2772==
==2772== All heap blocks were freed -- no leaks are possible
==2772==
==2772== For lists of detected and suppressed errors, rerun with: -s
==2772== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/12.in
==2990== Memcheck, a memory error detector
==2990== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2990== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2990== Command: ./main
==2990==
==2990== error calling PR_SET_PTRACER, vgdb might block
ev1
ev2
ev3
ev4
ev5
ev6
ev7
ev8
ev1
ev2
ev3
ev4
ev5
ev6
ev7
ev8
==2990==
==2990== HEAP SUMMARY:
==2990==     in use at exit: 0 bytes in 0 blocks
==2990==   total heap usage: 12 allocs, 12 frees, 8,432 bytes allocated
==2990==
==2990== All heap blocks were freed -- no leaks are possible
==2990==
==2990== For lists of detected and suppressed errors, rerun with: -s
==2990== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/13.in
==2991== Memcheck, a memory error detector
==2991== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2991== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2991== Command: ./main
==2991==
==2991== error calling PR_SET_PTRACER, vgdb might block
ev1
ev2
ev3
ev4
ev5
ev6
ev7
ev8
ev1
ev2
ev3
ev4
ev6
ev7
ev8
ev1
ev2
ev3
ev4
ev6
ev7
ev8
==2991==
==2991== HEAP SUMMARY:
==2991==     in use at exit: 0 bytes in 0 blocks
==2991==   total heap usage: 11 allocs, 11 frees, 8,408 bytes allocated
==2991==
==2991== All heap blocks were freed -- no leaks are possible
==2991==
==2991== For lists of detected and suppressed errors, rerun with: -s
==2991== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/14.in
==2992== Memcheck, a memory error detector
==2992== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2992== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2992== Command: ./main
==2992==
==2992== error calling PR_SET_PTRACER, vgdb might block
ev1234567890qwe
==2992==
==2992== HEAP SUMMARY:
==2992==     in use at exit: 0 bytes in 0 blocks
==2992==   total heap usage: 4 allocs, 4 frees, 8,240 bytes allocated
==2992==
==2992== All heap blocks were freed -- no leaks are possible
==2992==
==2992== For lists of detected and suppressed errors, rerun with: -s
==2992== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/15.in
==2993== Memcheck, a memory error detector
==2993== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2993== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2993== Command: ./main
==2993==
==2993== error calling PR_SET_PTRACER, vgdb might block
empty
NULL
==2993==
==2993== HEAP SUMMARY:
==2993==     in use at exit: 0 bytes in 0 blocks
==2993==   total heap usage: 3 allocs, 3 frees, 8,216 bytes allocated
==2993==
==2993== All heap blocks were freed -- no leaks are possible
==2993==
==2993== For lists of detected and suppressed errors, rerun with: -s
==2993== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/16.in
==2994== Memcheck, a memory error detector
==2994== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2994== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2994== Command: ./main
==2994==
==2994== error calling PR_SET_PTRACER, vgdb might block
ev1
NULL
==2994==
==2994== HEAP SUMMARY:
==2994==     in use at exit: 0 bytes in 0 blocks
==2994==   total heap usage: 4 allocs, 4 frees, 8,240 bytes allocated
==2994==
==2994== All heap blocks were freed -- no leaks are possible
==2994==
==2994== For lists of detected and suppressed errors, rerun with: -s
==2994== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/17.in
==2995== Memcheck, a memory error detector
==2995== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2995== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2995== Command: ./main
==2995==
==2995== error calling PR_SET_PTRACER, vgdb might block
ev1
pass
==2995==
==2995== HEAP SUMMARY:
==2995==     in use at exit: 0 bytes in 0 blocks
==2995==   total heap usage: 5 allocs, 5 frees, 8,264 bytes allocated
==2995==
==2995== All heap blocks were freed -- no leaks are possible
==2995==
==2995== For lists of detected and suppressed errors, rerun with: -s
==2995== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/18.in
==2996== Memcheck, a memory error detector
==2996== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2996== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2996== Command: ./main
==2996==
==2996== error calling PR_SET_PTRACER, vgdb might block
ev1
ev2
ev3
ev1
ev2
ev1
empty
==2996==
==2996== HEAP SUMMARY:
==2996==     in use at exit: 0 bytes in 0 blocks
==2996==   total heap usage: 6 allocs, 6 frees, 8,288 bytes allocated
==2996==
==2996== All heap blocks were freed -- no leaks are possible
==2996==
==2996== For lists of detected and suppressed errors, rerun with: -s
==2996== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
gabriel@DESKTOP-4LKDMB8:~/intro_c/quiz1/os202210u1e11-GabrielCornejoB/problem1$ valgrind --leak-check=full ./main <./tests/19.in
==2997== Memcheck, a memory error detector
==2997== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2997== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==2997== Command: ./main
==2997==
==2997== error calling PR_SET_PTRACER, vgdb might block
ev1
ev2
ev3
ev2
ev3
ev3
empty
==2997==
==2997== HEAP SUMMARY:
==2997==     in use at exit: 0 bytes in 0 blocks
==2997==   total heap usage: 6 allocs, 6 frees, 8,288 bytes allocated
==2997==
==2997== All heap blocks were freed -- no leaks are possible
==2997==
==2997== For lists of detected and suppressed errors, rerun with: -s
==2997== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
