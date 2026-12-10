CXX ?= g++
CXXFLAGS ?= -O3 -march=native -std=c++20 -Wall -Wextra -fPIC -Iinclude -Isrc

BUILD_DIR ?= build
BIN_DIR ?= bin

TARGET_SEARCH_CLI = $(BIN_DIR)/router-search
TARGET_SEARCH_TEST = $(BIN_DIR)/test_search

.PHONY: all clean test install

all: $(TARGET_SEARCH_CLI) $(TARGET_SEARCH_TEST)

$(BIN_DIR):
	mkdir -p $@

$(TARGET_SEARCH_CLI): src/search_cli.cpp src/search_engine.cpp src/search_engine.h | $(BIN_DIR)
	$(CXX) $(CXXFLAGS) src/search_cli.cpp src/search_engine.cpp -o $@
	@echo "Built $@"

$(TARGET_SEARCH_TEST): tests/test_search.cpp src/search_engine.cpp src/search_engine.h | $(BIN_DIR)
	$(CXX) $(CXXFLAGS) tests/test_search.cpp src/search_engine.cpp -o $@
	@echo "Built $@"

test: all
	@echo "=== Running Search Engine Unit Tests ==="
	$(TARGET_SEARCH_TEST)
	@echo "All tests passed!"

install: all
	@mkdir -p $(HOME)/.local/bin
	cp $(TARGET_SEARCH_CLI) $(HOME)/.local/bin/
	chmod +x $(HOME)/.local/bin/router-search
	@echo "Installed router-search to $(HOME)/.local/bin/"

clean:
	rm -rf $(BIN_DIR) $(BUILD_DIR)
