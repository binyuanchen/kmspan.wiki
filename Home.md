Welcome to kmspan!

A 'span' is a series of Kafka messages that are related to each other from an user's point of view. For example, when a user writes some code to read a file and transform each line of the file to a Kafka message and send them to Kafka, all messages in this file can be considered in the same span. Or the user may consider all messages transformed for all lines in several files to be in the same span, the definition of span is driven by business asks. At times, we may wonder, when is the end of a span? Naturally, Kafka producer is the role that knows the first message and the last message in the span. But knowing this usually does not help, as the question before usually means how to find out when the last message is processed. The process means the user-specific doing calculation on the message and persisting results.

Here is where kmspan comes to rescue.

    *span BEGIN - an event that signifies the time right before the first message of a span is being processed,
    *span END - an event that signifies the time right after the last message of a span is being processed,
    *span boundary - the BEGIN and/or the END events of a span,
    *span interval - the elapse of time bounded by the START and END events of a span.

However, in many cases, only producers knowing the boundary of a span is not enough. It makes more sense for Kafka consumers to know the boundary of the span, as consumers are typically the role that performs business operations for received messages: for example, consumers process each message which includes do some calculation on the message and persist the results into a backend storage. If consumers can detect the BEING/END of a span, preferably even the boundaries of different spans in ordered fashion, consumers can do more useful things, for example, consumers can raise 'a span is completed' event for each span, in the order of their completion (remember, the completion is more than 'the last message is sent to Kafka', it is, 'the last message has been processed(calculation on it is done and results are persisted)').




