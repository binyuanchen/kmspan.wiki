Welcome to kmspan!

A 'span' is a series of Kafka messages that are related to each other from an user's point of view. For example, when a user writes some code to read a file and transform each line of the line to a Kafka message and send them to Kafka. All messages in this file can be considered in the same span. Or the user may consider all messages transformed for all lines in several files to be in the same span.
