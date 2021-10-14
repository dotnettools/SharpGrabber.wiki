# Building a Grabber
First things first. To start grabbing stuff, the first thing you'll need is to build a grabber - the sole purpose of `GrabberBuilder`.
It provides a fluent way to build a multi-grabber.

## Example

    var grabber = GrabberBuilder.New()
                                .UseDefaultServices()
                                .AddYouTube()
                                .AddInstagram()
                                .AddVimeo()
                                .AddHls()
                                .AddPornHub()
                                .Build();

**Note:** You need to install corresponding grabber packages to be able to add them to the grabber builder e.g. `SharpGrabber.YouTube`.

# Grabbing Resources
*TODO*

# Selecting Resources
*TODO*
