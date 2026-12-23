---
# You may edit these three lines. They should match index.md.
title: The Sixth Korea Logic Day 2027
subtitle: "Co-located with the Set Theory Winter School"
description: January 14 – 16, 2027 • Yonsei University, Seoul

# Do not change the lines below.
lang: en
permalink: /2027/abstracts/
primary_links:
 -
  link: /2027/
  name: Korea Logic Day 2027
 -
  link: /kr/2027/abstracts/
  name: 한국어
---

<!--
  HOW TO ADD AN ABSTRACT: copy the example below, paste it outside this comment
  under the right heading, and fill it in. Leave an empty line between paragraphs.
  You can write mathematics in Unicode (e.g. ω₁, ℵ₀, ⊢, →).

### Firstname Lastname (University): _"Title of the talk"_

Text of the abstract.
-->

## Invited Talks

### [Hanul Jeon](https://hanuljeon95.github.io) (TU Wien)

**The Cosmic Horror of Mathematical Truth**

괴델의 불완전성 정리는 충분한 산술을 포함하는 재귀적으로 공리화 가능한 건전한 이론마다 참이지만 그 이론에서 증명할 수 없는 명제가 존재함을 보여주었다. 그런데 그러한 명제들은 과연 우리에게서 얼마나 멀리 떨어져 있을까? 증명할 수 있는 명제라면 그 증명이 얼마나 어려울지 미리 알 수 있을까? 더 나아가, 우리가 증명하고자 하는 명제를 진술하는 것조차 우리의 능력을 벗어나는 일일 수 있을까? 이번 발표에서는 논리학적 도구를 통해 이러한 질문들을 살펴볼 것이다.

### [Joonhee Kim](https://kim-joonhee.github.io) (KIAS)

**Modeling property in positive logic**

In recent years, positive logic has been increasingly studied as an alternative to classical first-order logic. Roughly speaking, positive logic is the same as classical first-order logic except that negation is not allowed in the construction of well-formed formulas. Interestingly, classical first-order logic can also be regarded as a special case of positive logic, by taking its Morleyization. The study of generalized indiscernibles and modeling property in classical first-order theories has led to a number of interesting results. It deals with a form of homogeneity of sets of parameters indexed by structures. For a given set of parameters indexed by a structure I, the modeling property of I guarantees the existence of an I-indiscernible that preserves all the information encoded in the EM-type of the original indexed set. It is known that in classical first-order theory, the modeling property of I can be characterized in terms of its structural Ramsey property. In this talk, I will explain how we can define the modeling property in positive logic and why it is difficult to study it in the same way as in classical first-order logic. I will also present some recent work on this topic.

### [Chanwoo Lee](https://chanwoo-lee-phil.github.io/) (Ajou University)

**수학적 이해의 가치 정렬**

수학적 개념, 명제, 정리, 증명 등을 이해한다는 것은 무엇인가? 그리고 이러한 수학적 이해는 어떤 가치를 갖는가? '수학적 이해의 가치'는 대형언어모형의 수학적 발견이 우후죽순처럼 생겨나는 현 시점에서 점점 논쟁적인 화두가 되어가고 있다. 본 발표에서는 인공지능 담론에서 인용되는 이른바 '가치 정렬' 개념을 빌어 전통적으로 수학적 이해가 어떻게 가치 정렬을 이루었는지, 그리고 증명 자동화의 시대에 이러한 가치 정렬이 어떤 변화를 겪고 있는지를 검토할 것이다. 그렇다면 이러한 수학적 이해에 얽힌 변화는 바람직한 흐름인가, 바람직하지 못한 흐름인가? 이 질문에 대한 하나의 대답을 제시하는 대신, 본 발표에서는 이러한 변화의 수용이 갖는 논리적/철학적 귀결을 검토할 것이다. 이를테면 이러한 변화가 '인식적 정당화' 및 '앎' 같은 전통인식론적 개념에 미치는 함축은 무엇인지, 사회인식론적 관점에서 인공지능의 주체성을 판단하는 문제에 대해 어떤 함축을 갖는지, 그리고 수학 (및 과학) 활동의 목적을 잠재적으로 바꿀 것인지 등을 검토함으로써, 수학적 이해에 얽힌 현시점의 급격한 변화를 두고 우리가 가질 수 있는 태도를 점검해볼 실마리를 찾고자 한다.

### [Hyoyoon Lee](https://sites.google.com/view/hyoyoonlee/home) (Sogang University)

**Preliminaries in Set Theory**

We briefly review basic concepts of set theory, including the axioms of ZFC, proper classes, ordinals, cardinals, transfinite induction, and cofinality. This talk will provide some background knowledge for the Set Theory Winter School.

### [Hyunwoo Lee](https://sf.snu.ac.kr/hyunwoo.lee/) (Seoul National University)

**An Introduction to Differential Dynamic Logic**

Differential dynamic logic (dL) is a logic for specifying and reasoning about hybrid systems, which combine discrete controllers with continuous physical dynamics. Such systems arise naturally in many applications, including autonomous vehicles, robotics, and cyber-physical systems.

This introductory talk presents the basic ideas of dL and illustrates how logical reasoning can be used to verify the safety of physical systems. We introduce the syntax, semantics, and basic proof principles of dL through simple examples, highlighting how properties of continuous dynamics can be established without explicitly solving differential equations. We also briefly discuss some of its theoretical properties, including relative completeness and the non-eliminability of differential cuts.

The talk assumes no prior knowledge of hybrid systems or control theory.


## Invited Talks (Students)

### Jaden Jorradol (KAIST)

**Implementation of p-summable sequence on iRRAM**

iRRAM is a C++ library for Exact Real Computation: processing continuous data (apparently) without approximation errors, by computing in automatically chosen, sufficiently high but finite precision. This report describes the design of an extension to the sequence spaces ℓ^p(ℤ) over ℝ and ℂ, and the mathematical argument behind each design choice. To make the norm computable, the user supplies a tail function alongside the computable sequence. It maps k to an index N such that the p-sum of entries beyond N is at most 2^(-k); the partial norm up to N then approximates the p-norm within 2^(-k) by Minkowski's inequality. The tail function is propagated through the vector space operations by the triangle inequality, with corresponding shifts for sums and scalar multiples. The inner product of ℓ^p and ℓ^q (1/p+1/q=1) and the convolution into ℓ^r (1/r=1/p+1/q−1) are computed via corresponding inequalities on the tail function, using bounds on norms. The conjugacy condition is decidable for rational exponents and checked exactly, whereas for real exponents it remains a precondition. In case p=infinity, there exists no tail function, so the norm is withheld; the type system for p distinguishes these cases. Finally, since iRRAM re-evaluates computations at increasing precision, pseudo-random sequences must be identical on every evaluation; with the help of iRRAM-random library, the seed is fixed across iterations and the sequence depends only on the seed and the prescribed norm bound.

### [Yeonhong Kim](https://kyh155727.github.io/) (Jeonbuk National University)

**Deduction theorem of unit-free substructural logics and axiomatic semilinear extensions**

Semilinear logics are based on a Hilbert-style metarule called the semilinearity property (SLP): if Γ, 𝜑 → 𝜓 ⊢ 𝜒 and Γ, 𝜓 → 𝜑 ⊢ 𝜒 then Γ ⊢ 𝜒. This rule ensures that the logic is complete with respect to the class of models that are linearly ordered by the matrix preorder induced by the implication. If we can establish a generalized form of the deduction theorem, called the parametrized local deduction theorem (PLDTM), we can reduce the metarule to a class of axioms, called prelinearity. In Cintula–Noguera–Horčík’s weakly implicative logic framework, PLDTM can be established by using the residuated unit 1, and PLDTM says that, in substructural logics, the premises of a Hilbert-style consequence can be described in the form of iterated and conjuncted deduction terms when they are discharged into the conclusion. In this presentation, we investigate the method for generalizing the result to substructural logics syntactically lacking 1, using formulas that we call local units. Based on this approach, we provide a simple axiomatic system of a semilinear logic that a class of unit-free substructural fuzzy logics, such as generalizations of left-continuous overlap function logics and left-continuous m(c)anorm-based logics, probably share.

### Chanjin Park (UNIST)

**computability and geometry**

Mathematics aims to prove theorems within a given axiomatic system. Conversely, reverse mathematics seeks to determine how strong an axiomatic system is required to prove a specific theorem. Within this field, Constructive Reverse Mathematics (CRM) starts from intuitionistic logic and investigates how much classical principles (or non-computability) are needed to prove a given theorem.

A central focus of CRM is the implication relationships (separation) between two non-computable principles. To clarify these separations, a semantic framework is required, and a topos can serve as one such semantics. In this talk, I will explain how topos semantic (Kripke-Joyal semantic) can be used to solve separation problems.


## Set Theory Winter School

TBA
