CXX      = g++
ELF2AIF  = elf2aif
TARGET   = !RunImage
ELF      = mini_elf

CXXFLAGS = -O2 -Wall -Wextra -std=c++11 -mthrowback -IOSLib: -Isrc/h
LDFLAGS  = -static -LOSLib: -lOSLib32

OBJS     = src.o.main \
	src.o.Workspace \
	src.o.FileTree \
	src.o.GapBuffer \
	src.o.SyntaxHighlighter \
	src.o.ActivityBar

all: $(TARGET)

$(TARGET): $(ELF)
	$(ELF2AIF) $(ELF) $(TARGET)
	SetType $(TARGET) FF8

$(ELF): $(OBJS)
	$(CXX) -o $@ $(OBJS) $(LDFLAGS)

$(OBJS): src.o.%: src.cpp.%
	$(CXX) $(CXXFLAGS) -x c++ -MMD -MF src/d/$* -c $< -o $@

-include src.d.main \
	src.d.Workspace \
	src.d.FileTree \
	src.d.GapBuffer \
	src.d.SyntaxHighlighter \
	src.d.ActivityBar

clean:
	remove $(ELF)
	remove $(TARGET)
	wipe src.o.* ~C~V
	wipe src.d.* ~C~V