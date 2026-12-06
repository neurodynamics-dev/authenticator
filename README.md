# authenticator

Validação dos documentos emitidos pelo SOMA (`auth.neurodynamics.dev`). A página chama `doc_validar` no Supabase e mostra a ficha do documento, a situação (válido ou revogado) e o que ele declara.

Tipos com tratamento próprio:

- **Declaração de vínculo** e **declaração de participação**: o texto vem do mesmo modelo que desenhou o PDF (`doc-nro.js`, servido pelo SOMA).
- **Manifesto de movimentação de patrimônio** (SOMA 2.34.0): a ficha mostra o trajeto, quem responde pela movimentação e **a situação da movimentação agora** (aprovada, saída registrada, retorno, prorrogada com manifesto substituto, cancelada ou expirada); abaixo, em destaque, a declaração de que os bens pertencem exclusivamente à NeuroDynamics PD&I e não à UFMG nem a outra instituição (ou, no comodato, a quem pertencem e que estão sob guarda da NeuroDynamics), os bens com registro e IDs e as aprovações. O manifesto não tem assinatura: tudo fica registrado no SOMA.
