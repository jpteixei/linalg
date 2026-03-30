CFLAGS = -Wall -Wextra -O0 -fPIC -Iinclude
LIBNAME = liblinalg.a
CC = gcc

# Caminho e nome da biblioteca externa
LIB_ANTERIOR_PATH = /c/Users/joaop/OneDrive/Desktop/Drive_Sync/Iniciacao_Cientifica/Codigos/GitHub/codigos/krylov_subspace_methods/mmio
LIB_ANTERIOR_NAME = mmio

# **Adiciona o caminho dos headers na compilação**
CFLAGS += -I$(LIB_ANTERIOR_PATH)

# Adiciona o caminho da biblioteca externa em LDFLAGS
LDFLAGS = -L$(LIB_ANTERIOR_PATH)

# Adiciona a inclusão da biblioteca externa em LIBS
LIBS = -l$(LIB_ANTERIOR_NAME)

SRC = linalg.c
OBJ = $(SRC:.c=.o)

# Regra padrão
all: $(LIBNAME)

# Cria a biblioteca estática (.a)
$(LIBNAME): $(OBJ)
	ar rcs $@ $^

# Compila cada .c em .o
%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

# Limpa arquivos gerados
clean:
	rm -f $(OBJ) $(LIBNAME)