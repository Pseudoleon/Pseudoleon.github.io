---
layout: post
title: "LakeCTF '26 Quals - Code-Based"
tags: ["write-up"]
usemathjax: true
---

There are not many[^little] code-based challenges in the CTF space, so I thought a write-up would be useful to anyone looking to learn more. More so, this challenge was especially educational as it forces one to understand so many aspects of how codes actually work, and most tutorials on the topic admittedly are not that great. Note that this challenge is not a code-based cryptography challenge: it is simply a code-based challenge.

[^little]: This kinda implies there's some to begin with. There was one at last year's LakeCTF finals, but... I don't remember playing any others? At least proper code-based ones, and not `copy paste attack from X paper` ones. Well, come to think of it, the LakeCTF finals one was lowkey just that...

The write-up is structured in two parts: going over the prerequisites, and then tackling the challenge. If you already know what a (GRS) code is, feel free to skip the first bit!

## Problem statement

The challenge source is all one, rather small Sage file (well, that and an accompanying output file). Here's the meat of it:

```python
q=65537
F = GF(q)
k=20
n=k*k*2

alpha=random.sample(list(F),k=n)
while True:
	beta=[F.random_element() for a in range(n)]
	if 0 in beta:
		continue
	break
assert(len(set(alpha))==len(alpha))

Crs = codes.GeneralizedReedSolomonCode(alpha, k, beta)

num=1
denom=5

samples=[]

for _ in range(10):
	c=Crs.random_element()
	error=[int(secrets.randbelow(denom)<num)*F.random_element() for i in range(n)]
	c=[a+b for (a,b) in zip(c,error)]
	samples.append(c)

F=open("output.py","w")
F.write(f"{samples=}\n")

G=Crs.generator_matrix()
G=G.echelon_form()

key=sha256(G)
cipher=AES.new(key,AES.MODE_ECB)
enc=cipher.encrypt(flag)
F.write(f"enc=bytes.fromhex('{enc.hex()}')\n")
F.close()
```

The challenge source is surprisingly short. To summarise it further, we instantiate a Generalised Reed-Solomon (GRS) error-correcting code. The generator matrix is kept secret from us, and it is our goal to recover it. To that end, 10 random messages are sampled and encoded. They are then modified such that 20% of their entries are errors. Under standard circumstances, you'd just correct the error knowing the code's generator matrix, and recover the messages. This is obviously not possible.

Word salad? Maybe. But firstly, what the hell is a code?

### Intro to codes

Okay so, error-correcting codes, right. What are they? It's the stuff we use to correct errors!! Seriously though, parity checks should come to mind, and the idea can be extended to Hamming codes, which might also be familiar. Turns out, there's many families of codes to find and correct errors. A very famous one is the aforementioned Reed-Solomon code.

b-but codes! scary! okay, so here's all you *really* need to know regarding how codes work

- Error-correcting codes are means by which we can map a message to a codeword and vice versa. A codewords is special in that, even if it has some errors (flipped/randomised/wrong values), we can usually recover the original codeword, and inherently the message. 
- They are usually defined with two attributes: the code's total block size, $$n$$, and the supported message length, $$k$$. It follows that a codeword is larger than a message, and that it can correct no more than $$n-k$$ errors (otherwise our error-free positions are smaller than the actual message!)
- If the code is linear, that is, the transformation from message into codeword is a linear transformation (and so representable by a so-called generator matrix), we can easily imagine the code space as a vector space. Then, if a codeword contains errors, the decoding procedure is really about finding the nearest point (i.e., valid codeword) to the faulty codeword.

Right! Kinda abstract, but the vibes are there. Notably, pretty much all important codes are linear, so the last point is especially important. To formalise, we have a message space consisting of message vectors $$m$$ that, using the generator matrix $$G$$, we can transform into a codeword $$c$$ belonging to the overall code space as spanned by the columns of the matrix. The implication here is also that the linear combination of codewords does lead to a valid codeword. 

All this does lend itself to another notion, namely (minimum) distance. Succinctly, it is the minimal possible distance between any two codewords in the code space, measured usually via Hamming distance. For a codeword that has errors, we can measure its distance to the closest valid codeword, which may or may not be its original! The minimum distance is then also how many errors we can tolerate before the original codeword can no longer be recovered. A lattice is a helpful visualisation here.

I repeat myself a lot because I felt it's really important to be able to imagine all this, and maybe one of the above statements makes more sense than the others. I think the core behind every challenge involving linear algebra is two-fold: to understand which parts are linear, and to visualise the involved vector spaces. The usual issue with the latter is that they have more than three dimensions, but there are established tricks to resolving this!

![How to imagine in higher dimensions by yelling](/assets/posts/lake-quals/warning.png)
 <!-- https://www.cs.toronto.edu/~hinton/coursera/lecture2/lec2.pdf -->

#### Generalised Reed-Solomon Codes

Reed-Solomon codes are a clever (and simple!) way of doing error correction. [The Wikipedia](https://en.wikipedia.org/wiki/Reed%E2%80%93Solomon_error_correction#Constructions_(encoding)) is a pretty good overview of how, exactly, it is represented, but in short, our messages are interpreted as polynomials of degree at most $$k-1$$. The encoding procedure is the evaluation of them on n different points (i.e., the alphas). Error-correction follows from interpolating evaluations such that the degree is not larger than $$k-1$$. Generalised Reed-Solomon codes just introduce the betas, a scalar that multiplies each column, so each evaluation is actually of the form $$f(\alpha_i) \beta_i$$. Reed-Solomon codes are also optimal in that they correct as much as is possible!

Now, we can interpret a GRS codeword as the evaluation of the message on a lot of evaluation points (alphas) all multiplied by various scalars (betas). Nice! Except some of our evaluations are going to be noisy/useless :v

### hell. (the actual challenge)

Fwiw, I had to go through all the aforementioned understanding myself too, and then some. Did you know they used RS on the Voyager? Well, neither did I before this challenge. I honestly thought I knew codes quite well, but knowing McEliece or Niederreiter was bloody useless here. So the focus was on how the code itself is structured.

Now the core of the challenge was really just getting the generator matrix. Finding all the errors was not technically needed for this. So I figured there were two possible paths to take:

- Find a way to directly recover the alpha and beta values to reconstruct $$G$$
- Find a way to detect and/or correct a lot/all of the errors, and proceed from there..?

The first approach is something called [blind reconstruction](https://ieeexplore.ieee.org/abstract/document/9529049) and so is not out of the question, however I genuinely could not make much sense of the paper, beyond the fact that they assume a single error per codeword (whereas we have way more than that). Safe to say, I didn't spend too much time on that.

The second approach is motivated by the intuition that it is probably not hard to reconstruct $$G$$ from many codewords we know to be error-free. It seems to be just a linear algebra problem, and at this point, that was the least of our concerns. The problem there was, okay, *how* do we check what has an error or not? My initial idea was along the lines of taking $$N$$ random evaluations of a message, and interpolate that, and if it's of a degree of $$k-1$$ or less, it's good! And if not, the degree distance from $$k-1$$ bounds the number of errors present at least. In case it's not obvious, this is worthless *because we don't know the evaluation points* (though this is pretty much how you are supposed to decode GRS codes if you do...). To recover $$G$$, we need the evaluation points, and to get the evaluation points, we need the original message polynomials, and to recover them we probably need to correct the codewords, and to correct we need G... man...

#### above and beyond

Now I got to thinking: our issue is that our codewords have a lot of errors/noise, and also that we do not have many of them. Crucially, if we just had (a) more messages, and (b) less errors, we could reconstruct at least a part of $$G$$. And if we can reconstruct a part of $$G$$, i.e., recover some of the alphas and betas, we could recover the message polynomials. And if we can recover them, we can recover more of the alphas and betas, and eventually recover $$G$$. Probably. I didn't have any of that actually planned out, but something something linear algebra yeah we got this (<-- I do think this way of thinking is actually quite useful in CTFs, in that you isolate likely subproblems and just try solving those, even if it is not clear what to do after)

Since GRS is linear, we can linearly combine codewords and remain in the code space, and get more that way. But what about the noise[^noise-error]? Well, it sucks. If you combine two codewords, and at least one of them is noisy on some evaluation point, then so will be their combination. So noise increases a lot the more you combine them. Okay, what if we just multiply a codeword by a scalar? That obviously leads to the same amount of noise, and gives us a new codeword! True! And that's when I actually thought about how we would go on about recovering a part of $$G$$, and realised I'd really like to have linearly independent codewords, so both approaches suck regardless :)

[^noise-error]: The write-up uses noise and errors interchangeably if only because the author is lazy, but then so does the literature... I think it's that the information-theory folk like the mental model of a noisy chanel, while cryptographers prefer seeing it as injected errors, especially as those are something you can use to build code-based schemes. Regardless, if I had to suffer through it, who am I to make you miss out on the fun of it :)

I spent an embarrassingly long time being stuck here, just reading papers hoping to get some idea. Around now, I discover something called the Sidelnikov-Shestakov attack which, for a small(!) set of codewords, recovers the generator matrix $$G$$! Exactly what we need! Except it requires error-free codewords. Ugh. Also like it does not exist hello why is the only link paywalled and inaccessible w scihub. I did find the (probably way better written) Wieschebrink attack paper, which also discusses the S-S attack, but also makes some nice observations w.r.t. GRS codes. Namely, it mentions the idea of multiplying polynomials. Wack. But by now it is 4am and I go to bed, determined to solve this after some good rest...

#### many dimensions, much wow

Sike. I awaken after 2 hours with my head fucking pounding, but the matrix is there, I see with my mind's eye, it is there in my dreams[^dreams]. I get to work.

[^dreams]: If you do crypto, do you ever dream about the challenge you're solving? I've started incorporating short naps into CTFs as a way to process a lot of information, and it's eery in how much it helps. I wonder if I am just insane. Please let me know if you do this too!

So what if we multiply codewords pairwise? Is that a codeword? Kinda. Take two message polynomials $$f_1$$ and $$f_2$$ and their corresponding codewords, $$c_1$$ and $$c_2$$. The pairwise product of the codewords is then

$$
c_1 \star c_2 = (f_1(\alpha_1) \cdot f_2(\alpha_1) \cdot \beta_1^2, f_1(\alpha_2) \cdot f_2(\alpha_2) \cdot \beta_2^2, \ldots, f_1(\alpha_k) \cdot f_2(\alpha_k) \cdot \beta_k^2)
$$

The messages are now of a larger degree (specifically 2k-2), but for the exact same evaluation points (and slightly different, but related betas --- we just squared them). The result looks a lot like a GRS codeword; in fact, if our original code was $$GRS_{n, k}(\alpha, \beta)$$, then the new codeword belongs exactly to $$GRS_{n, 2k-1}(\alpha, \beta^2)$$ -- we abuse notation here by having $$\beta^i$$ mean the $$i$$-th power of every element of $$\beta$$. We can also define $$C^d = GRS_{n, d \cdot (k - 1) + 1}(\alpha, \beta^d)$$.

If our original codewords were in $$C$$, we can refer to the code space of the pairwise one as $$C^2$$. Naturally, we can choose a higher degree too: for 3, we are looking for all the combinations by which we multiply three codewords. We also don't have to use all the messages either, we could look at just a subset of them. Why is this higher-dimensional code space interesting to us? In part, because it has a lot of codewords we know! It's very easy to see that, with a modest degree and taking just a few codewords to build it from, we get a lot of information about it. Specifically, choosing from $$s$$ messages, and a code space degree of $$d$$, we can construct $$\binom{s+d-1}{d}$$ new codewords belonging to $$C^d$$. But as we made mention of earlier, having a lot of codewords means very little if our errors grow too. However, as it turns out, the size of the known code space grows much faster than the occurrence of errors.

$$
G_{C^d} = 
\begin{bmatrix}
\beta_1^d & \beta_2^d & \ldots & \beta_n^d \\
\beta_1^d \cdot \alpha_1 & \beta_2^d \cdot \alpha_2 & \ldots & \beta_n^d \cdot \alpha_n \\
\vdots & \vdots & \ddots & \vdots   \\
\beta_1^d \cdot \alpha_1^{d\cdot(k-1)} & \beta_2^d \cdot \alpha_2^{d\cdot(k-1)} &\ldots  & \beta_n^d \cdot \alpha_n^{d\cdot(k-1)} 
\end{bmatrix}
$$

> Above we can see what the generator matrix for $$C^d$$ looks like. Every codeword in $$C^d$$ is a vector multiplying it

Let's arrange the new "codewords" into columns, each being one of size $$n$$. Recall that we are only really interested in error-free columns, as defined by the error-free evaluation of different polynomials for the same evaluation point. If none of the evaluations had an error, then any combination of polynomials for the same evaluation point are going to be error-free as well. That is, we can "expand" this one column into a larger, error-free one. Since we can expect such an initial column to be entirely error-free with probability $$0.8^s$$, we are certain we can find quite a few of them. However, we still have columns with errors to filter out. How can we do this?

Take a step back and look at the resulting matrix. There are some real codewords in there, but also plenty with at least one error. A column with an error is most likely not a part of the code space. Similarly, those without any errors definitely are. Since the code space is of a limited dimension, namely $$d \cdot (k - 1) + 1$$, if we have more error-free columns than that, they will always be linearly dependent on the others present. Meanwhile, columns with errors are likely to be interpreted as just random columns linearly independent of all others.

So, if we look at the kernel of the resulting matrix, we can expect it to isolate the exact columns that are "clean"! Note that, it is possible that a column with an error also finds its way in there. This goes on to show that there's a few caveats that exemplify why choosing the right degree $$d$$ and number of samples $$s$$ is important:

- There are more columns with errors than those without any. As such, if our matrix has more columns than rows (i.e., more than $$n$$), we will have linear dependence by definition. This is likely to result in our columns with errors being included in the kernel. It follows that we cannot make the matrix too big.
- The matrix still needs to be big enough that the percentage of clean columns, that being $$0.8^s$$, is larger than the message size in $$C^d$$, i.e., larger than $$d \cdot (k-1) + 1$$

So we need to balance these. Ideally, we are also interested in finding columns of the original codewords that are entirely clean, rather than just partially. That is, we would like to use up all of our samples. This is technically entirely optional, but it does simplify recovery. It does prove simple enough though, as in each iteration we recover columns good for the samples tested, and we can just overlap them. In addition, so long as we cover the entire code space, there is also no harm in running a few extra runs to definitely rule out any dirty columns that could have snuck in!

The logic for doing this looks something like so:

```python
# Helper func to combine d message polynomials
def mons(monomials, deg):
    out = []
    for chosen_mons in combinations_with_replacement(monomials, deg):
        t = prod(chosen_mons)
        out.append(t)
    return out

d, m  = 6, 7 # yup, these work, there might be better ones tho!

cutoff = 4 # rather arbitrary
choices = list(combinations(list(range(10)), m))
shuffle(choices)

good = set(range(n))
for choice in tqdm(choices[:cutoff]):
    monomials = [[samples[i][j] for i in choice] for j in range(n)]

    h = [mons(monomial, d) for monomial in monomials]
    H = matrix(F, h).T

    # The H matrices are can be up to rank n.
    # The matrix almost certainly has superfluous rows of C^d
    # If we remove a column from a matrix, and the rank reduces, 
    # we don't learn anything but, if it does not change, it is
    # with very high probability to have been in C^d
    
    # that is, we are looking for vectors inside
    # the matrix that are linearly dependent on others
    
    # this is just the kernel!
    # if we overlap enough kernels, we get the solve

    K = H.right_kernel_matrix()
    assert K.rank() > 0, "bad parameter choices for m and d"
    
    # if it's in the kernel, then that position is probably error-free/good
    # some intuition is that the kernel would zero out the errors but 
    # would linearly combine the good vectors 
    maybe_good = {i for i in range(n) if not K.column(i).is_zero()}
    good = good.intersection(maybe_good)
```

This way, we can recover the columns we believe to be clean, i.e., error-free. All that's left is, well, everything else. 

#### errors recovered, what now?

we have errors! nice! and, uh, can we use them?

Well, let's reflect back on what can we actually do with this. For starters, we can now build $$C^d$$ (sub)spaces much better since we know exactly how to make valid codewords. So that's nice. Can we use this?

Recall the Sidelnikov-Shestakov attack mentioned much earlier, and how it needs clean codewords to recover $$G$$. Thing is, even knowing which entries in our original codewords are bad, we still cannot recover entire codewords in $$C$$! Not to mention that the S-S attack also requires us to have our codewords span a full-rank matrix. Ugh, a pain. This is two problems, and we actually have the exact tools to address this!

Firstly, more codewords. Well, we just saw how to do this. We can just build a bigger codespace for which we have more codewords! Say, $$C^2$$ works, though something bigger can also do the job. What about the fact some alphas are simply impossible to have a clean evaluation for? Well, we can just... ignore them... Remember, alphas are largely superfluous, we have more than enough to reconstruct a message, so we can just pretend our code has less of them. And that works for now. Applying the S-S attack on a subspace of $$C^2$$ does give us 80-ish values of alphas! And no betas, or anything else. But hey, that's a start! Since it's all just a system of linear equations, it's easy to solve, and will pretend it didn't take me hours to properly arrange the values (alternatively, you could just toss it all into Groebner or the like, and not have to think hard).

So, to recap, we now have:
- The error positions!
- The messages!
- Alphas and betas..? Wait, are these even the same ones? Did these not get malformed at some point?

Yup! While the messages are obviously invariable, the alphas and betas are kinda fucked up from all the transformations we've been doing. It might be possible to accurately follow through on, exactly, where and what went wrong, but damn does that seem like a lot of effort. Instead, we recompute.

#### victory lap, a.k.a. waiting on a 15 minute brute-force

So, we have messages, and want to recover alphas. There are probably multiple approahes to this, but a simple one is to go alpha by alpha, evaluate all the message polynomials on it, divide them to cancel out the betas, and see if they result in what we expect them to be when we do the same via the values provided to us. Sometimes (well, often) this doesn't hold because an error messes it up. But we expect there to be at least two polynomials with error-free evaluations, ideally three or more. With an alpha recovered, it is easy to find the beta. A rough approach can be found below, coupled with precomputing the polynomial evaluations to speed things along (this barely helped).

```python
LIMIT = 5
TABLE = {a : {j: message_polynomials[j](a) for j in range(10)} for a in range(q)}
for idx in tqdm(range(n)):
    votes = [0 for _ in range(q)]
    t = alphas_full[idx]
    candidates = list(range(q))
    for a in candidates:
        for s1, s2 in aa:
            try:
                if TABLE[a][s1]/TABLE[a][s2] == F(samples[s1][idx])/F(samples[s2][idx]):
                    votes[a] += 1
            except ZeroDivisionError:
                pass
            if votes[a] >= LIMIT:
                break
        if votes[a] >= LIMIT:
            break
        
    m = max(votes)
    a = votes.index(m)
    alphas_full[idx] = a
    s = set()
    for fidx, f in enumerate(fs):
        b = f(a)/samples[fidx][idx]
        if b in s:
            betas_full[idx] = b^-1
            break
        else:
            s.add(b)    
```

If you're reading this, I'm curious if you had a better approach. After all the elegance of earlier, this brute force seemed almost primitive, given a glimpse of a bright future and then thrown back into the stone age. Cryptography's such a cruel mistress.
<!-- TODO  -->

## Remarks

I really liked this challenge, and thank KLPP for writing such a lovely one. It was really elegant (for the most part), and flowed so nicely. Realising that the same trick used to recover the errors is then used to execute the Sidelnikov-Shestakov attack was one hell of a dopamine hit in the moment. This is exactly the type of challenge that got me into CTF'ing in the first place, so it's quite nice that such a neat no-AI event managed to convince me why it is worth trying to make no-AI CTFs happen in the first place.

I would also like to thank the LakeCTF orga for making this event happen at all! It's mighty brave to be trying to organise something like this in the environment we're in. The fact it came and went with minimal (public) issues was awesome. Hope to shake hands in Lausanne :)