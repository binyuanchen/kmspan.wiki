Welcome to kmspan!

A 'span' is a series of Kafka messages that are related to each other from an user's point of view. For example, when a user writes some code to read a file and transform each line of the file to a Kafka message and send them to Kafka, all messages in this file can be considered in the same span. Or the user may consider all messages transformed for all lines in several files to be in the same span, the definition of span is driven by business asks.

Naturally, we can see, the Kafka producer that are reading from files and sending messages is the role that actually knows the boundary of a span: the first message is the BEGIN of the span, the last message is the END of the span.
