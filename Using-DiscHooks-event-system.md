## How does it work?
This page will guide you through the event-system of DiscHook. Everytime
a packet is marked as pending, sending or send the event-manager will
post an event to all listeners. Please keep in mind that DiscordWebhookPackets
are using Optionals so you can ensure their existence using `isPresent()` and get
its value through `get()`. Also important: Every listener must implement `WebhookListener`!

## An example
```java
public class TestListener implements WebhookListener
{

    public void onMessagePending(WebhookPendingEvent ev)
    {
        System.out.println("PENDING (" + ev.getPacket().getUsername().get() + "): " + ev.getPacket().getContent().get());
    }

    public void onMessageSending(WebhookSendingEvent ev)
    {
        System.out.println("SENDING (" + ev.getPacket().getUsername().get() + "): " + ev.getPacket().getContent().get());
    }

    public void onMessageSend(WebhookSendEvent ev)
    {
        System.out.println("SEND (" + ev.getPacket().getUsername().get() + "): " + ev.getPacket().getContent().get());
    }

}
```

## Register your listener
```java
YOUR_HOOK.getEventManager().registerListener( new YOUR_LISTENER() );
```