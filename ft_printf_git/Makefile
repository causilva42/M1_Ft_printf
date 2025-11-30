# **************************************************************************** #
#                                                                              #
#                                                         :::      ::::::::    #
#    Makefile                                           :+:      :+:    :+:    #
#                                                     +:+ +:+         +:+      #
#    By: causilva <@student.42lisboa.com>           +#+  +:+       +#+         #
#                                                 +#+#+#+#+#+   +#+            #
#    Created: 2025/04/30 10:44:39 by causilva          #+#    #+#              #
#    Updated: 2025/05/26 13:05:59 by causilva         ###   ########.fr        #
#                                                                              #
# **************************************************************************** #

NAME = libftprintf.a

SOURCES = mandatory/ft_printf.c \
		mandatory/prints.c

BONUS_SOURCES = bonus/ft_printf_bonus.c \
				bonus/fill_flags_bonus.c \
				bonus/prints_bonus.c \
				bonus/prints_helpers_bonus.c

LIB_SOURCES = lib/ft_strlen.c \
			lib/ft_strchr.c \
			lib/ft_strcpy.c

OBJECTS = $(SOURCES:.c=.o) $(LIB_SOURCES:.c=.o)

BONUS_OBJECTS = $(BONUS_SOURCES:.c=.o) $(LIB_SOURCES:.c=.o)

CC = cc

CFLAGS = -Wall -Wextra -Werror


all: $(NAME)

$(NAME): $(OBJECTS)
	rm -f $(NAME)
	ar -rcs $(NAME) $(OBJECTS)

bonus: .bonus

.bonus: $(BONUS_OBJECTS)
	rm -f $(NAME)
	ar -rcs $(NAME) $(BONUS_OBJECTS)
	@touch .bonus

clean:
	rm -f $(OBJECTS) $(BONUS_OBJECTS)
	@rm -f .bonus

fclean: clean
	rm -f $(NAME)

re: fclean all

.PHONY: all bonus clean fclean re
