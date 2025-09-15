# joey
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Scale With Setters | Predictable Client Acquisition</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;900&display=swap" rel="stylesheet">
    <style>
        /* CSS Reset/Normalization */
        *, *::before, *::after { box-sizing: border-box; }
        body, h1, h2, h3, h4, p, figure, blockquote, dl, dd { margin: 0; }
        ul[role='list'], ol[role='list'] { list-style: none; padding: 0; }
        html { scroll-behavior: smooth; }
        body { min-height: 100vh; text-rendering: optimizeSpeed; line-height: 1.5; }
        a:not([class]) { text-decoration-skip-ink: auto; }
        img, picture, video, canvas, svg { max-width: 100%; height: auto; display: block; }
        input, button, textarea, select { font: inherit; }
        @media (prefers-reduced-motion: reduce) {
          html:focus-within { scroll-behavior: auto; }
          *, *::before, *::after { animation-duration: 0.01ms !important; animation-iteration-count: 1 !important; transition-duration: 0.01ms !important; scroll-behavior: auto !important; }
        }

        /* Custom Styles */
        html, body {
            overflow-x: hidden;
        }
        body {
            font-family: 'Inter', sans-serif;
            background-color: #000000;
            color: #E5E7EB; /* A light gray for better readability than pure white */
        }
        .text-cyan-accent {
            color: #22d3ee;
        }
        .bg-cyan-accent {
            background-color: #22d3ee;
        }
        .border-cyan-accent {
            border-color: #22d3ee;
        }
        .cta-button {
            transition: all 0.3s ease;
            box-shadow: 0px 5px 15px rgba(34, 211, 238, 0.3);
        }
        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0px 8px 25px rgba(34, 211, 238, 0.4);
        }
        .fascination-headline {
            font-size: 2.5rem;
            font-weight: 900;
            line-height: 1.2;
            text-align: center;
            margin-bottom: 2rem;
            background: -webkit-linear-gradient(45deg, #22d3ee, #a5f3fc);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .section-padding {
            padding: 6rem 1rem;
        }
        .container {
            width: 100%;
            max-width: 900px;
            margin-left: auto;
            margin-right: auto;
            padding-left: 1rem;
            padding-right: 1rem;
        }
        p, li {
            font-size: 1.125rem;
            line-height: 1.7;
            max-width: 720px;
            margin-left: auto;
            margin-right: auto;
        }
        .benefit-list li {
            background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 20 20' fill='%2322d3ee'%3E%3Cpath fill-rule='evenodd' d='M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z' clip-rule='evenodd' /%3E%3C/svg%3E") no-repeat left center;
            padding-left: 2.5rem;
            background-size: 1.5rem;
            margin-bottom: 1.5rem;
        }
        .faq-item {
            border-bottom: 1px solid #374151;
            padding: 1.5rem 0;
        }

        /* Responsive Adjustments */
        @media (max-width: 768px) {
            .fascination-headline {
                font-size: 2rem;
            }
            .section-padding {
                padding: 4rem 1rem;
            }
            p, li {
                font-size: 1rem;
            }
        }
    </style>
</head>
<body class="antialiased">

    <!-- 1. INTERRUPT (HERO SECTION) -->
    <header class="section-padding text-center">
        <div class="container">
            <p class="text-cyan-accent font-semibold uppercase tracking-widest mb-4">FOR COACHES, CONSULTANTS & AGENCIES MAKING AT LEAST $5,000/MO</p>
            <h1 class="text-4xl md:text-6xl font-black text-white leading-tight mb-4">How To Add 5-10 Qualified Sales Calls To Your Calendar Daily With The ‘Self-Sustaining Funnel™’ System</h1>
            <h2 class="text-xl md:text-2xl text-gray-300 max-w-4xl mx-auto mb-8">...Without Wasting Another Dollar On Ads That Don't Work Or Relying On Inconsistent Referrals.</h2>

            <!-- VSL Icon -->
            <div class="max-w-3xl mx-auto mb-8 cursor-pointer rounded-lg overflow-hidden shadow-2xl shadow-cyan-500/20">
                <div class="relative">
                    <img src="https://placehold.co/1200x675/000000/FFFFFF?text=WATCH+THIS+NOW" alt="Video thumbnail showing a promise of scaling a business" class="w-full">
                    <div class="absolute inset-0 bg-black bg-opacity-30 flex items-center justify-center">
                        <svg class="w-24 h-24 text-white opacity-80" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor">
                            <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd" />
                        </svg>
                    </div>
                </div>
            </div>

            <!-- Primary CTA Button -->
            <a href="#offer" class="cta-button inline-block bg-cyan-accent text-black font-bold text-xl px-12 py-4 rounded-md uppercase tracking-wider">
                Book My Free Strategy Call
            </a>
            <p class="text-gray-400 mt-3 text-sm">Limited spots available this week</p>
        </div>
    </header>

    <!-- 2. ENGAGE & AGITATE -->
    <section class="section-padding bg-gray-900/50">
        <div class="container text-center">
            <h2 class="fascination-headline">Does This Sound Familiar?</h2>
            <div class="text-left space-y-6">
                <p>Another morning. You open your calendar.</p>
                <p>Empty spaces stare back at you. That little knot in your stomach tightens.</p>
                <p>The ad manager dashboard tells a familiar, painful story. Money out... trickles in.</p>
                <p>You’ve tried everything, haven't you?</p>
                <p>You hired that marketing agency that promised you the world but delivered a portfolio of excuses. You bought the courses, watched the webinars, and tried to piece together a funnel from a dozen different "gurus."</p>
                <p>Each month feels like a roll of the dice. A good referral comes in, and you can breathe. Then... silence. The anxiety creeps back in.</p>
                <p>You know you have a service that changes lives. But if you can't get in front of the right people, consistently, what's the point?</p>
                <p>The cost of doing nothing is more than just lost revenue. It's the nights spent staring at the ceiling, wondering if you made the right choice. It's the family time you miss because you're always "on," trying to land that next client.</p>
                <p>But what if there was a way to make client acquisition as predictable as turning on a tap? A proven method that doesn't rely on luck, hope, or expensive agencies.</p>
            </div>
        </div>
    </section>

    <!-- 3. EDUCATE (ORIGIN STORY) -->
    <section class="section-padding">
        <div class="container text-center">
            <h2 class="fascination-headline">The One Flaw In 99% of Client Acquisition Models</h2>
            <div class="text-left space-y-6">
                <p>For years, we observed hundreds of service businesses stuck in the same cycle of "feast or famine."</p>
                <p>They all had one thing in common: they were using isolated tactics instead of an integrated system.</p>
                <p>They'd run some Facebook ads. They'd post on social media. They'd build a complicated funnel. But nothing connected. The ads didn't speak to the funnel. The funnel didn't filter for the right people. It was a Frankenstein's monster of marketing parts.</p>
                <p>The breakthrough came when we stopped asking, "How do we get more leads?" and started asking, "How do we build a machine that produces high-value clients automatically?"</p>
                <p>The answer wasn't another tactic. It was a complete system. One that attracts, nurtures, qualifies, and books calls with your ideal clients... all in one seamless flow.</p>
                <p>We call it the Self-Sustaining Funnel™. Because once it's running, it fuels itself. It's the exact opposite of the chaotic, piecemeal approach that's been keeping you stuck and stressed.</p>
            </div>
        </div>
    </section>

    <!-- 4. PRESENT THE GODFATHER OFFER -->
    <section id="offer" class="section-padding bg-gray-900/50">
        <div class="container">
            <h2 class="fascination-headline">Introducing The Self-Sustaining Funnel™ System</h2>
            <div class="text-left space-y-6 mb-12">
                 <p>This isn't just a funnel. It's a complete client acquisition and fulfillment operating system designed to install predictability into your business.</p>
                <p>It works by combining three critical pillars that most businesses ignore:</p>
                <p><strong>1. Irresistible Offer Engineering:</strong> We help you craft a "Godfather" offer so compelling, your ideal clients feel foolish saying no.</p>
                <p><strong>2. Automated Appointment Engine:</strong> We build the machine that turns strangers into booked, qualified sales calls on your calendar, day in and day out.</p>
                <p><strong>3. Scalable Fulfillment Blueprint:</strong> We install the systems to deliver amazing results for your clients without you becoming the bottleneck, allowing you to grow without breaking.</p>
                <p>Here’s a glimpse of what this will do for you...</p>
            </div>
            
            <ul class="benefit-list text-left space-y-6 list-none p-0">
                <li>A complete 'Client Magnet' ad framework <strong>so you can stop guessing and start attracting a flood of ready-to-buy leads</strong>, making you the most sought-after expert in your niche.</li>
                <li>Our proprietary 'Calendar Filler' script for your setters <strong>so they can convert conversations into booked appointments with ease</strong>, turning you into a sales powerhouse whose calendar is always full.</li>
                <li>Done-for-you KPI tracking dashboards <strong>so you know your numbers inside and out, and can make smart decisions based on data, not gut feelings</strong>, giving you the confidence of a seasoned CEO.</li>
                <li>The 'Objection Melter' sales process <strong>so you can handle any concern a prospect throws at you and close deals at higher rates</strong>, becoming known as the go-to authority who always gets results.</li>
                <li>A 7-figure fulfillment system template <strong>so you can onboard and manage clients seamlessly without working more hours</strong>, allowing you to scale your business while actually getting your life back.</li>
                <li>Our 'No-Brainer Offer' creation process <strong>so you can structure a deal so good people feel stupid saying no</strong>, transforming you from a 'service provider' into a market leader.</li>
                <li>Plug-and-play email nurture sequences <strong>that build trust and desire with your leads automatically</strong>, so you show up as the only logical choice when they're ready to buy.</li>
                <li>The 'Freedom Framework' for hiring and delegation <strong>so you can finally remove yourself from the day-to-day operations</strong>, becoming a true business owner, not just an overworked freelancer.</li>
                <li>Advanced retargeting campaigns that follow up with prospects <strong>so no lead ever falls through the cracks</strong>, ensuring you extract maximum value from every dollar you spend on marketing.</li>
                <li>A referral generation system that turns happy clients into your best salespeople <strong>so you get a steady stream of warm, easy-to-close leads for free</strong>, building a business with a rock-solid foundation.</li>
                <li>Weekly 'Scale Session' coaching calls with our experts <strong>to get personalized feedback and overcome any roadblock instantly</strong>, so you're never left alone and always have a clear path forward.</li>
                <li>Access to our private client community <strong>so you can network with other high-level entrepreneurs</strong>, building partnerships and friendships that will last a lifetime.</li>
            </ul>
        </div>
    </section>

    <!-- 5. PROOF (PRODUCT INTRODUCTION) -->
    <section class="section-padding">
        <div class="container text-center">
            <h2 class="fascination-headline">Stop Buying The Parts. Get The Whole Machine.</h2>
            <div class="text-left space-y-6">
                <p>You’ve seen the other options.</p>
                <p><strong>The Marketing Agency:</strong> They charge you $5k-$10k a month to run your ads, but they don't care about your sales process, your offer, or your profit margins. When the ads don't work, they blame your business. You're left with a lighter wallet and the same problems.</p>
                <p><strong>The DIY Course:</strong> You pay $2,000 for a library of pre-recorded videos. There's no support, no personalization. You're left to figure it out on your own, and a few weeks later, you've lost momentum and motivation.</p>
                <p><strong>The 'Scale With Setters' Program is different.</strong></p>
                <p>This isn't a course where we just give you information. This is a done-with-you implementation program where we work side-by-side with you to build and launch your Self-Sustaining Funnel™.</p>
                <p>We help build the funnel. We help write the ads. We help train your setter. We help install your fulfillment systems.</p>
                <p>We are your strategic partners, fully invested in your success. Because when you win, we win.</p>
            </div>
        </div>
    </section>

    <!-- 6. ADDRESS OBJECTIONS (FAQ SECTION) -->
    <section class="section-padding bg-gray-900/50">
        <div class="container">
            <h2 class="fascination-headline">Your Questions, Answered.</h2>
            <div class="max-w-3xl mx-auto">
                <div class="faq-item">
                    <h3 class="text-xl font-bold text-white mb-2">This sounds expensive. What's the investment?</h3>
                    <p class="text-gray-300">If you're looking for a cheap $997 course, this isn't it. This is a high-touch implementation program for serious business owners who understand that investing in a system that can add 6-figures to their revenue is the fastest path to growth. We'll discuss the exact investment on our call, once we're both certain we can get you an immense return.</p>
                </div>
                <div class="faq-item">
                    <h3 class="text-xl font-bold text-white mb-2">Will this work for my specific niche?</h3>
                    <p class="text-gray-300">The Self-Sustaining Funnel™ is built on the core principles of human psychology and direct response marketing, not fleeting tactics. That's why it works for coaches, consultants, and agencies across dozens of niches. On our call, we can show you examples of clients in fields similar to yours.</p>
                </div>
                <div class="faq-item">
                    <h3 class="text-xl font-bold text-white mb-2">I'm already so busy. How much time will this take?</h3>
                    <p class="text-gray-300">This program is designed to SAVE you time in the long run. There is an upfront time investment to build the system, typically a few hours per week for the first 4-6 weeks. But once the machine is built, it runs largely on its own, freeing you up to focus on what you do best.</p>
                </div>
                <div class="faq-item">
                    <h3 class="text-xl font-bold text-white mb-2">I'm not technical. Can I actually implement this?</h3>
                    <p class="text-gray-300">Yes. This is a 'done-with-you' program. We provide the templates, the guidance, and the support to handle all the technical pieces. You don't need to be a tech wizard. You just need to be coachable and ready to take action.</p>
                </div>
                <div class="faq-item">
                    <h3 class="text-xl font-bold text-white mb-2">What if I don't get results?</h3>
                    <p class="text-gray-300">This brings us to our guarantee...</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 7. REVERSE THE RISK & CALL TO ACTION -->
    <section class="section-padding text-center">
        <div class="container">
            <h2 class="fascination-headline">Your Path To A Predictable Business Starts Now</h2>
            <p class="text-2xl mb-8">Here’s how we’re going to get you from inconsistent clients to a calendar packed with qualified sales calls.</p>
            
            <div class="border-2 border-cyan-accent rounded-lg p-8 max-w-3xl mx-auto bg-gray-900/50 text-left">
                <h3 class="text-3xl font-bold text-white mb-4 text-center">Book Your FREE 'Scale Session' Today</h3>
                <ul class="list-disc list-inside space-y-3 mb-6">
                    <li>A private 45-minute call to diagnose the bottlenecks in your client acquisition process.</li>
                    <li>A custom-built 'Scale Roadmap' outlining the exact steps to install a predictable system in your business.</li>
                    <li>If we're a good fit to help you implement it, we'll discuss what that looks like. If not, the roadmap is yours to keep, for free.</li>
                </ul>

                <div class="text-center">
                     <a href="#offer-cta" class="cta-button inline-block bg-cyan-accent text-black font-bold text-xl px-12 py-4 rounded-md uppercase tracking-wider">
                        Book My Free Strategy Call
                    </a>
                    <p class="text-gray-400 mt-3 text-sm">This is not a sales pitch in disguise. It's a real strategy session.</p>
                </div>
            </div>

            <div class="mt-12">
                <h3 class="text-2xl font-bold text-white">Our "More Calls Or We Pay You" Guarantee</h3>
                <p class="max-w-3xl mx-auto mt-4">We are so confident in this system that we offer an unheard-of guarantee. If you implement the Self-Sustaining Funnel™ and don't at least DOUBLE the number of qualified sales calls you're currently getting within 90 days, we will not only refund your entire investment... we will personally work with you for free until you do.</p>
                <p class="font-bold mt-2">The risk is 100% on us.</p>
            </div>

            <div id="offer-cta" class="mt-12">
                <p class="text-yellow-400 font-bold text-lg mb-4">Warning: Due to the hands-on nature of this program, we only take on 5 new clients per month to ensure results. Spots are filled on a first-come, first-served basis.</p>
                <a href="#" class="cta-button inline-block bg-cyan-accent text-black font-bold text-2xl px-16 py-5 rounded-md uppercase tracking-wider">
                    Claim Your Spot Now
                </a>
            </div>
        </div>
    </section>

    <footer class="text-center py-8 bg-gray-900/50">
        <div class="container">
            <p class="text-gray-500">&copy; 2025 Scale With Setters. All Rights Reserved.</p>
        </div>
    </footer>

</body>
</html>
