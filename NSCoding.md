# NSCoding

## What?

This is a boilerplate code generator for Objective-C serializations using `NSCoding`.

## Why?

Less typing and sets you up with some good starting forms to build your serialization code around.

## How

Usage: `conyard-nscoding generate file ivar:type,ivar:type,...`

* `file` is the output location of the files to be generated.
* The last argument is a comma-separated list of ivars and their types. If I had an `NSString` called `foo` and an `NSInteger` called `bar`, I'd enter that as `foo:object,bar:NSInteger`.

So if I ran this:

    conyard-nscoding generate ~/Desktop/MyClass.m foo:object,bar:NSInteger

What I would get is one file, `~/Desktop/MyClass.m`, with a bunch of boilerplate code to be copy-pasted into your code. So, if I were to start with the following object:

    // MyObject.h
    @interface MyObject : NSObject
    @property (readwrite, retain) NSString* foo;
    @property (readwrite, assign) NSInteger bar;
    @end

    // MyObject.m
    @implementation MyObject
    @synthesize foo;
    @synthesize bar;
    @end

And I called the following:

    conyard-nscoding generate ~/Desktop/MyClass.m foo:object,bar:NSInteger

As output I would get this:

    #pragma mark NSCoding
    
    - (id)initWithCoder:(NSCoder*)aDecoder
    {
        self = [self init];
        if (self) {
            if (![aDecoder allowsKeyedCoding])
                [NSException raise:kUnkeyedCodingError
                            format:@"I cannot instaniciate an %@ from an unkeyed coder!", NSStringFromClass([self class])];
            
            int64_t svid = [aDecoder decodeInt64ForKey:kSerialVersionKey];
            switch (svid) {
                case kSerialVersionId: // the current version
                    self.bar = [aDecoder decodeNSIntegerForKey:kBar];
                    self.foo = [aDecoder decodeObjectForKey:kFoo];
                    
                    break;
                default:
                    [NSException raise:kUnknownSerialVersionIdError
                                format:@"I cannot instaniciate an %@ from an archive of version %d!", NSStringFromClass([self class]), svid];
                    break;
            }
        }
        
        return self;
    }
    
    - (void)encodeWithCoder:(NSCoder*)aCoder
    {
        if (![aCoder allowsKeyedCoding])
            [NSException raise:kUnkeyedCodingError
                        format:@"I cannot serialize an %@ to an unkeyed coder!", NSStringFromClass([self class])];
        
        [aCoder encodeInt64:kSerialVersionId forKey:kSerialVersionKey];
        
        [aCoder encodeNSInteger:bar forKey:kBar];
        [aCoder encodeObject:foo forKey:kFoo];
        
    }

(Among some other things which really aren't too interesting). Please note that the exact output might change in later versions.
    
## Other Notes

I'm using my best existing technique for generating `NSCoding` code, detailed on [[my blog|http://chrismiller.at/blog/2011/09/20/nscoding-tips/]].