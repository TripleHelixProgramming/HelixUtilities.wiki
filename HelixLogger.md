HelixLogger is a logging tool used to log data to a csv file located on the roboRIO.

# Setup
The first thing you will need to do before you start logging data is setup what data the logger will save.
To do this you'll access the Singleton instance of HelixLogger and add Sources to it. There are several different source options provided.

* public void addSource(String name, Supplier<Object> supplier)
* public void addDoubleSource(String name, Supplier<Double> supplier)
* public void adFloatSource(String name, Supplier<Float> supplier)
* public void addShortSource(String name, Supplier<Short> supplier)
* public void addIntegerSource(String name, Supplier<Integer> supplier)
* public void addLongSource(String name, Supplier<Long> supplier)
* public void addBooleanSource(String name, Supplier<Boolean> supplier)
* public void addStringSource(String name, Supplier<String> supplier)
* public void addCharacterSource(String name, Supplier<Character> supplier)

HelixLogger.getInstance().addDoubleSource("TOTAL CURRENT", pdp::getTotalCurrent);