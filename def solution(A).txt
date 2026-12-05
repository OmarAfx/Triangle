def solution(A):
    # After sorting, A[i+2] is the biggest of the three,
    # so the other two conditions hold automatically
    A.sort()
    N = len(A)

    # Stop 2 before the end so A[i+2] exists.
    # If N < 3, range is empty, the loop never runs, and we return 0.
    for i in range(N - 2):
        if A[i] + A[i + 1] > A[i + 2]:
            return 1

    return 0