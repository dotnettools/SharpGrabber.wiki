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

    var grabResult = await grabber.GrabAsync(new Uri("https://www.youtube.com/watch?v=LTseTg48568"));

Then you can access the collection of all grabbed resources from `grabResult.Resources`.

# Selecting Resources

    var info = grabResult.Resource<GrabbedInfo>();
    var images = grabResult.Resources<GrabbedImage>().ToArray();
    var mediaFiles = grabResult.Resources<GrabbedMedia>().ToArray();
    Console.WriteLine("Found {0} images and {1} media files", images.Length, mediaFiles.Length);
