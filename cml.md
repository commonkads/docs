# Conceptual Modeling Language

In the CommonKADS methodology, the knowledge model is defined in layers: Domain, Inference, and Task knowledge. The Domain knowledge specifies knowledge and information types that are the subjects of our reasoning. The inference model and task model work together inside the Knowledge Model to separate what reasoning steps are possible from how and in what order those steps are controlled to achieve a goal.

In CommonKADS, the specification language for the Knowledge Model is called CML (Conceptual Modeling Language; note that KML is typically a typo for CML, or refers to Knowledge Modeling Language in later/derived frameworks). CML covers both textual and graphical notations; this document focuses on the textual BNF-style syntax for the Domain, Inference, and Task knowledge layers.

```txt
KNOWLEDGE-MODEL <model-name>;
  DOMAIN-KNOWLEDGE
    <domain-schema-definitions>
    <knowledge-base-definitions>
  END DOMAIN-KNOWLEDGE;

  INFERENCE-KNOWLEDGE
    <knowledge-role-definitions>
    <inference-definitions>
    <transfer-function-definitions>
  END INFERENCE-KNOWLEDGE;

  TASK-KNOWLEDGE
    <task-definitions>
    <task-method-definitions>
  END TASK-KNOWLEDGE;
END KNOWLEDGE-MODEL [<model-name>];
```

## Domain Model Structure

Defines the domain ontology (Domain Schema) and instances/rules (Knowledge Base).

- **Domain Schema** — declares the vocabulary: value types, concepts, relations, and rule types that describe the domain. This is the structural layer all knowledge base entries conform to.
- **Knowledge Base** — holds the actual content: concept instances, relation tuples, and instantiated rules grounded in the domain schema.
- **Value types** — define the shape of data: enumerated lists or numeric ranges, with a measurement level (nominal, ordinal, interval, or ratio).
- **Rule types** — define causal or logical patterns (such as causes or restricts) that can be instantiated as specific rules in the knowledge base.

### CML

```
DOMAIN-SCHEMA <schema-name>;

  VALUE-TYPE <type-name>;
    VALUE-LIST: { <val-1>, <val-2>, ... };   /* or RANGE: <min> .. <max> */
    TYPE: NOMINAL | ORDINAL | INTERVAL | RATIO;
  END VALUE-TYPE;

  CONCEPT <concept-name>;
    SUB-TYPE-OF: <super-concept-name>;
    PROPERTIES:
      <prop-name>: <value-type-or-concept>;
    AXIOMS:
      <logical-expressions>;
  END CONCEPT;

  RELATION <relation-name>;
    ARGUMENT-1: <concept-or-role>;
    ARGUMENT-2: <concept-or-role>;
    PROPERTIES:
      <prop-name>: <value-type>;
  END RELATION;

  RULE-TYPE <rule-type-name>;
    ANTECEDENT: <concept>.<property> <operator> <value>;
    CONSEQUENT: <concept>.<property> <operator> <value>;
    CONNECTION-SYMBOL: <symbol-name>;       /* e.g., causes, restricts */
  END RULE-TYPE;

END DOMAIN-SCHEMA;
```

```
KNOWLEDGE-BASE <kb-name>;
  USES-SCHEMA: <schema-name>;

  /* 1. Concept Instances */
  INSTANCE <instance-name>;
    INSTANCE-OF: <concept-name>;
    VALUES:
      <prop-1>: <value-1>;
      <prop-2>: <value-2>;
  END INSTANCE;

  /* 2. Relation Instances (Tuples) */
  TUPLE <relation-name>;
    ARGUMENT-1: <instance-1>;
    ARGUMENT-2: <instance-2>;
    VALUES:
      <prop-1>: <value-1>;
  END TUPLE;

  /* 3. Instantiated Domain Rules (Expressions) */
  RULE <rule-name>;
    INSTANCE-OF: <rule-type-name>;
    ANTECEDENT: <instance-or-var>.<prop> <operator> <value>;
    CONSEQUENT: <instance-or-var>.<prop> <operator> <value>;
  END RULE;

END KNOWLEDGE-BASE [<kb-name>];
```

## Inference Model Structure

The inference model represents the basic, implementation-independent reasoning steps applied to domain knowledge during problem solving. It acts as a dependency network rather than a strict control flow—showing which inferences connect to which data roles.

- Inference functions: The elementary reasoning operations (for example, abstract, select, match, or decompose) that take input roles and produce output roles.
- Transfer functions: Special boundary operations that move information into or out of the inference structure from external agents or sources (for example, obtain or present).
- Knowledge roles: Functional containers or slots that hold domain knowledge for a specific purpose during reasoning—such as case data, hypotheses, observables, or constraints. The same domain concept can play different roles across different inference steps.
- Data / control dependencies: Directed links showing how the output role of one inference function feeds the input role of another.

### CML

Defines Knowledge Roles (dynamic working-memory slots vs. static domain-knowledge links), Inferences, and Transfer Functions

```txt
INFERENCE-KNOWLEDGE <inf-knowledge-name>;

  KNOWLEDGE-ROLE <role-name>;
    TYPE: DYNAMIC | STATIC;
    DOMAIN-MAPPING: <concept | relation | rule-type | domain-model>;
  END KNOWLEDGE-ROLE;

  INFERENCE <inference-name>;
    OPERATION-TYPE: <canonical-inference>;  /* e.g., abstract, select, match, specify, generalize */
    ROLES:
      INPUT:  <dynamic-role-1>, <dynamic-role-2>;
      OUTPUT: <dynamic-role-3>;
      STATIC: <static-role-1>;
    SPECIFICATION:
      "<declarative description of input-to-output transformation>";
  END INFERENCE;

  TRANSFER-FUNCTION <transfer-name>;
    TYPE: OBTAIN | RECEIVE | PRESENT | PROVIDE;
    ROLES:
      INPUT:  <role-name>;   /* used for PRESENT / PROVIDE */
      OUTPUT: <role-name>;   /* used for OBTAIN / RECEIVE */
    EXTERNAL-AGENT: <agent-name>;
  END TRANSFER-FUNCTION;

END INFERENCE-KNOWLEDGE;
```

## Task Model Structure

The task model (and the task knowledge level within the knowledge model) defines goals and the control structure that governs how inference functions and subtasks are executed to reach those goals.

- Task goal and I/O specification: States the objective of the task (for instance, diagnosing a fault or assessing risk) along with its required inputs and expected outputs in domain-independent terms.
- Task decomposition hierarchy: Breaks a complex top-level task down into smaller subtasks until reaching primitive tasks that map directly onto inference functions.
- Task body (control flow): Specifies the execution order and control constructs—such as sequence, branching/conditionals, iteration/loops, and termination conditions—used to steer the inference structure.
- Organizational / agent context: In the broader CommonKADS task model outside the expertise core, tasks also connect to business processes, required competencies, and the human or software agents assigned to carry them out.

### CML

Separates Tasks (the what: goal and I/O signature) from Task Methods (aka Problem Solving Method (PSM); the how: decomposition and procedural control structure)

```txt
TASK-KNOWLEDGE <task-knowledge-name>;

  TASK <task-name>;
    GOAL: "<textual description of task objective>";
    ROLES:
      INPUT:  <role-1>, <role-2>;
      OUTPUT: <role-3>;
    SPECIFICATION:
      "<preconditions, postconditions, and functional requirements>";
  END TASK;

  TASK-METHOD <method-name>;
    REALIZES: <task-name>;
    DECOMPOSITION:
      TASKS: <subtask-1>, <subtask-2>;
      INFERENCES: <inference-1>, <inference-2>;
      TRANSFER-FUNCTIONS: <transfer-1>;
    ROLES:
      INTERMEDIATE: <internal-dynamic-role-1>;
    CONTROL-STRUCTURE:
      <procedural-control-statements>
  END TASK-METHOD;

END TASK-KNOWLEDGE;
```

Control structure grammar:

- Sequences: `<statement-1> ; <statement-2>`
- Invocations: `<inference-or-subtask>( <in-role-1>, ... -> <out-role-1>, ... )`
- Conditionals:
    ```txt
    IF <boolean-condition-on-roles> THEN
      <statements>
    ELSE
      <statements>
    END IF
    ```
- Loops:
    ```
    WHILE <boolean-condition> DO
      <statements>
    END WHILE

    REPEAT
      <statements>
    UNTIL <boolean-condition>
    ```
- Role operations:
    ```
    HAS-SOLUTION(<role>),
    EMPTY(<role>),
    <role> := <role> UNION <element>,
    <role> := <role> MINUS <element>.
    ```

## How They Fit Together

|Aspect|Domain Model|Inference Model|Task Model|
|---|---|---|---|
|Primary Question|What concepts, relations, and rules exist in this domain?|What reasoning steps and data roles exist?|What goal is pursued, and in what order do steps run?|
|Core Building Blocks|Value types, concepts, relations, rule types (schema); instances, tuples, rules (knowledge base)|Inference functions, transfer functions, knowledge roles|Goals, task decomposition tree, control flow (sequence, loops, conditions)|
|Nature of Structure|Declarative ontology and factual assertions about the domain|Declarative / relational network of reasoning capabilities|Goal-directed, hierarchical, and procedural control|
|Link to Domain Knowledge|Is the domain knowledge — defines the vocabulary and content that inference roles map to|Knowledge roles bind to domain concepts, relations, and rules|Primitive subtasks invoke inference functions operating on those roles|

Because inference structures are decoupled from task control and domain knowledge, CommonKADS lets engineers reuse task templates (such as diagnosis, assessment, or planning) across different domains or vary control strategies without rewriting the underlying domain knowledge.

## See also

- [concepts.md](concepts.md) — PSM templates and the reasoning behind the knowledge layers
- [architecture.md](architecture.md) — how the engine loads and executes knowledge models
