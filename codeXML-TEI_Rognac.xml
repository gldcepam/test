<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="2.0"
    xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
    xmlns:tei="http://www.tei-c.org/ns/1.0"
    exclude-result-prefixes="tei">

    <xsl:output method="html" html-version="5.0" encoding="UTF-8" indent="yes"/>

    <!-- Racine du document -->
    <xsl:template match="/">
        <html lang="fr">
            <head>
                <meta charset="UTF-8"/>
                <title>
                    <xsl:value-of select="//tei:titleStmt/tei:title"/>
                </title>
                <style>
                    body {
                        font-family: "Georgia", "Times New Roman", serif;
                        line-height: 1.6;
                        color: #222;
                        background-color: #f8f7f4;
                        margin: 0;
                        padding: 2rem;
                    }
                    header {
                        max-width: 1300px;
                        margin: 0 auto 2rem auto;
                        border-bottom: 2px solid #8b2635;
                        padding-bottom: 1rem;
                    }
                    h1 {
                        font-size: 1.5rem;
                        color: #8b2635;
                        margin-bottom: 0.3rem;
                    }
                    .meta {
                        font-size: 0.9rem;
                        color: #555;
                        font-style: italic;
                    }
                    .container {
                        display: grid;
                        grid-template-columns: 1fr 1fr;
                        gap: 2.5rem;
                        max-width: 1300px;
                        margin: 0 auto;
                    }
                    .colonne {
                        background: #fff;
                        padding: 2rem;
                        border: 1px solid #ddd;
                        box-shadow: 0 2px 6px rgba(0,0,0,0.05);
                    }
                    .colonne h2 {
                        font-size: 1.2rem;
                        text-transform: uppercase;
                        letter-spacing: 0.05em;
                        border-bottom: 1px solid #ccc;
                        padding-bottom: 0.5rem;
                        margin-top: 0;
                        color: #333;
                    }
                    .folio-header {
                        display: flex;
                        justify-content: space-between;
                        align-items: center;
                        background: #f0eee9;
                        padding: 0.5rem 1rem;
                        margin-bottom: 1.5rem;
                        font-size: 0.85rem;
                        border-left: 3px solid #8b2635;
                    }
                    .acte {
                        margin-bottom: 1.5rem;
                        padding-bottom: 1rem;
                        border-bottom: 1px dashed #e0e0e0;
                    }
                    /* Styles spécifiques à la vue diplomatique */
                    .diplomatique .acte {
                        display: grid;
                        grid-template-columns: 3fr 1fr;
                        gap: 1rem;
                    }
                    .marge {
                        font-size: 0.85rem;
                        color: #555;
                        border-left: 2px solid #ccc;
                        padding-left: 0.75rem;
                    }
                    .abbr {
                        border-bottom: 1px dotted #8b2635;
                        cursor: help;
                    }
                    /* Styles spécifiques à la vue modernisée */
                    .modernisee .acte-titre {
                        font-weight: bold;
                        font-size: 0.9rem;
                        color: #8b2635;
                        margin-bottom: 0.3rem;
                    }
                    .badge-peste {
                        display: inline-block;
                        background: #8b2635;
                        color: #fff;
                        font-size: 0.75rem;
                        padding: 0.1rem 0.4rem;
                        border-radius: 3px;
                        margin-left: 0.5rem;
                        font-family: sans-serif;
                    }
                    .persName { font-weight: 600; }
                    .placeName { font-style: italic; color: #2a5d67; }
                    .signed { font-style: italic; }
                </style>
            </head>
            <body>
                <header>
                    <h1><xsl:value-of select="//tei:titleStmt/tei:title"/></h1>
                    <div class="meta">
                        Source : <xsl:value-of select="//tei:msIdentifier/tei:repository"/> —
                        <xsl:value-of select="//tei:msIdentifier/tei:idno"/>
                        (Folio <xsl:value-of select="//tei:pb/@n"/>)
                    </div>
                </header>

                <main class="container">
                    <!-- COLONNE 1 : ÉDITION SEMI-DIPLOMATIQUE -->
                    <section class="colonne diplomatique">
                        <h2>1. Édition semi-diplomatique</h2>
                        <div class="folio-header">
                            <span><xsl:apply-templates select="//tei:fw[@place='top-left']" mode="diplomatique"/></span>
                            <span><strong>[<xsl:value-of select="//tei:stamp/text()[1]"/>]</strong></span>
                            <span><xsl:apply-templates select="//tei:fw[@place='top-right']" mode="diplomatique"/></span>
                        </div>
                        <xsl:apply-templates select="//tei:div[@type='acte']" mode="diplomatique"/>
                    </section>

                    <!-- COLONNE 2 : ÉDITION CRITIQUE MODERNISÉE -->
                    <section class="colonne modernisee">
                        <h2>2. Édition critique modernisée</h2>
                        <div class="folio-header">
                            <span>En-tête : <em>Tempus pestilentie</em> (« Temps de peste »)</span>
                            <span>Papier timbré : Généralité d'Aix</span>
                        </div>
                        <xsl:apply-templates select="//tei:div[@type='acte']" mode="modernisee"/>
                    </section>
                </main>
            </body>
        </html>
    </xsl:template>

    <!-- =================================================================== -->
    <!-- MODE 1 : ÉDITION SEMI-DIPLOMATIQUE                                  -->
    <!-- =================================================================== -->

    <xsl:template match="tei:div[@type='acte']" mode="diplomatique">
        <article class="acte">
            <div class="corps">
                <xsl:apply-templates select="tei:p" mode="diplomatique"/>
            </div>
            <aside class="marge">
                <xsl:apply-templates select="tei:note[@type='marginal']" mode="diplomatique"/>
            </aside>
        </article>
    </xsl:template>

    <!-- Sauts de ligne matérialisés par un retour à la ligne HTML et une barre oblique -->
    <xsl:template match="tei:lb" mode="diplomatique">
        <xsl:if test="position() &gt; 1">
            <xsl:text> /</xsl:text><br/>
        </xsl:if>
    </xsl:template>

    <!-- Choix éditorial : on retient <orig> et <abbr> -->
    <xsl:template match="tei:choice" mode="diplomatique">
        <xsl:apply-templates select="tei:orig | tei:abbr" mode="diplomatique"/>
    </xsl:template>

    <xsl:template match="tei:abbr" mode="diplomatique">
        <span class="abbr" title="Développement : {../tei:expan}">
            <xsl:apply-templates mode="diplomatique"/>
        </span>
    </xsl:template>

    <xsl:template match="tei:signed" mode="diplomatique">
        <span class="signed"><xsl:apply-templates mode="diplomatique"/></span>
    </xsl:template>

    <!-- =================================================================== -->
    <!-- MODE 2 : ÉDITION CRITIQUE MODERNISÉE                                -->
    <!-- =================================================================== -->

    <xsl:template match="tei:div[@type='acte']" mode="modernisee">
        <article class="acte">
            <div class="acte-titre">
                Acte n° <xsl:number count="tei:div[@type='acte']" format="1"/> —
                <xsl:value-of select="tei:p/tei:date/@when"/>
                <xsl:if test="contains(@ana, '#deces_peste')">
                    <span class="badge-peste">Mal contagieux (Peste)</span>
                </xsl:if>
            </div>
            <div class="corps">
                <xsl:apply-templates select="tei:p" mode="modernisee"/>
            </div>
        </article>
    </xsl:template>

    <!-- Gestion intelligente des sauts de ligne : suppression si coupure de mot (break="no") -->
    <xsl:template match="tei:lb" mode="modernisee">
        <xsl:choose>
            <xsl:when test="@break='no'"/>
            <xsl:otherwise><xsl:text> </xsl:text></xsl:otherwise>
        </xsl:choose>
    </xsl:template>

    <!-- Choix éditorial : on retient <reg> et <expan> -->
    <xsl:template match="tei:choice" mode="modernisee">
        <xsl:apply-templates select="tei:reg | tei:expan" mode="modernisee"/>
    </xsl:template>

    <!-- Mise en valeur sémantique des entités nommées -->
    <xsl:template match="tei:persName" mode="modernisee">
        <span class="persName"><xsl:apply-templates mode="modernisee"/></span>
    </xsl:template>

    <xsl:template match="tei:placeName" mode="modernisee">
        <span class="placeName"><xsl:apply-templates mode="modernisee"/></span>
    </xsl:template>

    <xsl:template match="tei:signed" mode="modernisee">
        <span class="signed"><xsl:apply-templates mode="modernisee"/></span>
    </xsl:template>

</xsl:stylesheet>