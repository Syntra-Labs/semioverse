BIN_DIR ?= $(HOME)/.local/bin

.PHONY: all install clean

all:
	@echo "taskflow is a standalone Python CLI (no native build required)."

install:
	mkdir -p $(BIN_DIR)
	ln -sf $(CURDIR)/bin/taskflow $(BIN_DIR)/taskflow
	ln -sf $(CURDIR)/bin/taskflow $(BIN_DIR)/agent

clean:
	@true
