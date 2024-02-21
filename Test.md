Test file
```
#include <stdio.h>
#include <string.h>
#include <limits.h>
#include <ctype.h>
#include <stdlib.h>
#include <unistd.h>
#include "libft.h"

int main(void)
{
	
	char str1[50] = "lorem fistrum por la gloria de mi madre";
	char str2[50] = "fistrum";
	int a = 128;

	printf("\nBefore: \n%s\n%s\n\n", str1, str2);

	char *puntero = ft_strnstr(str1, str2, 14);

	printf("After:  \n%s\n\n\n", puntero);

	printf("Isascii %d: %d\t", a, isascii(a));
	printf("IsasciiFT %d: %d\n\n", a, ft_isascii(a));

	char str3[10] = "0";
	printf("Atoi %s: %d\tAtoyFT %s: %d \n\n", str3, atoi(str3), str3, ft_atoi(str3));

	//printf("strlcpy: %s  %zu\t", dest, strlcpy(dest, "lorem ipsum dolor sit amet", -1));
	//printf("ftstrlcpy: %zu : %s\n", ft_strlcpy(dest, "lorem ipsum dolor sit amet", 15), dest);
	write(1, "\n", 1);
    //write(1, dest, 15);
	write(1, "\n", 1);

	char desti[50] = "mostro que te pasa";
	printf("strlcpy: %zu : %s\n", strlcpy(desti, "lorem ipsum dolor sit amet", 15), desti);
	write(1, "\n", 1);
    write(1, desti, 15);

	printf("\nftstrrchr: %s : %s\n", str1, strrchr(str1, '\0'));

	printf("\ncalloc: %s : %s\n", calloc(5, 5), ft_calloc(5, 5));

	printf("\nstrdup: %s : %s\n", strdup(str2), ft_strdup(str2));

	//printf("\nstrrchr: %s : %s\n", strchr(dest, '\0'), ft_strchr(dest, '\0'));

	//char dest[5] = "teste";
	//printf("\nstrrchr: %s : %s\n", strrchr(dest, 'e'), ft_strrchr(dest, 'e'));

	char test1[5] = "test\200";
	char test2[5] =	"test\0";

	int result1;
	int result2;

	result1 = strncmp(test1, test2, 6);
	result2 = ft_strncmp(test1, test2, 6);

	printf("\nstrncmp : ft_strncmp | %d : %d\n", result1, result2);

	char *result3 = "";
	result3 = ft_substr(result3, 5, 0);

	printf("\nft_substr | %s\n", result3);

	char *str5 = "lorem ipsum dolor sit amet";
	printf("\nft_substr | %s\n\n", ft_substr(str5, 7, 10));

	char *s = ft_strjoin("tripouille", "42");
	printf("strjoin: %s\n\n", s);

	char *sa = ft_strtrim("lorem ipsum dolor sit amet", "te");
	printf("strtrim: %s\n\n", sa);

	char **sae = ft_split("me como loss      moco ", ' ');
	printf("split: trip ouille\n\n");
	while (*sae)
	{
		printf("split: %s\n\n", *sae);
		sae++;
	}

	int na = -2147483648;
	printf("itoa: %s\n", ft_itoa(na));

	char *sf = "Hola";
	printf("strmapi: %s", ft_strmapi(sf, ft_strdup(sf)));

	return (0);
}
```