#  libft | My First C Library (42 Tokyo)

## 概要

`libft`は、42のカリキュラムで最初に取り組むプロジェクトです。C言語の標準ライブラリで提供されている一部の関数を、頼ることなくゼロから再実装します。

このプロジェクトの目的は、C言語の基本的な関数が内部でどのように動作しているかを深く理解し、メモリ管理やポインタ操作といったC言語の核心的な概念を完全にマスターすることです。この`libft`は、以降のすべてのC言語プロジェクトで再利用する、自分だけのオリジナルライブラリとなります。

## 主な機能

このライブラリには、以下のカテゴリに分類される関数が含まれています。

#### Part 1 - Libc Functions
標準Cライブラリ (`libc`) の基本的な関数を再実装しました。
-   **文字操作関数:** `isalpha`, `isdigit`, `isalnum`, `isascii`, `isprint`, `toupper`, `tolower`
-   **文字列操作関数:** `strlen`, `strchr`, `strrchr`, `strncmp`, `strnstr`, `strdup`, `strlcpy`, `strlcat`
-   **メモリ操作関数:** `memset`, `bzero`, `memcpy`, `memmove`, `memchr`, `memcmp`
-   **変換関数:** `atoi`
-   **メモリ確保関数:** `calloc`

#### Part 2 - Additional Functions
42のプロジェクトで頻繁に必要となる、より複雑で便利な関数を実装しました。
-   `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`, `ft_itoa`
-   `ft_strmapi`, `ft_striteri`
-   `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd`

#### Bonus Part
ボーナス課題として、データ構造の基本である連結リストを操作するための一連の関数を実装しました。
-   `ft_lstnew`, `ft_lstadd_front`, `ft_lstsize`, `ft_lstlast`, `ft_lstadd_back`
-   `ft_lstdelone`, `ft_lstclear`, `ft_lstiter`, `ft_lstmap`

## 使用方法

**1. ライブラリのコンパイル**

リポジトリをクローンし、`make`コマンドを実行すると、ライブラリファイル`libft.a`が生成されます。

```bash
git clone https://github.com/Tanimon0414/libft.git
cd libft
make
