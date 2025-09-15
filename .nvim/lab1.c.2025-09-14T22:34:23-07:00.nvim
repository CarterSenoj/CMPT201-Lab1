#define _POSIX_C_SOURCE 200809L

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(int argc, char **argv) {
  (void)argc;
  (void)argv;
  printf("Please enter some text: ");
  char *line = NULL;
  size_t n = 0;

  if (getline(&line, &n, stdin) != -1) {
    char *ret = NULL;
    char *saveptr = NULL;
    char *str = line;

    while ((ret = strtok_r(str, " ", &saveptr))) {
      printf(" %s\n", ret);
      str = NULL;
    }

  } else {
    printf("Failure reading line!\n");
  }

  if (line != NULL) {
    free(line);
  }
  return 0;
}
