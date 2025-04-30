RAVE vertex:
- paper: https://www.sciencedirect.com/science/article/pii/S0168900207017196
- on HEPFORGE: https://rave.hepforge.org
- on GitHub: https://github.com/WolfgangWaltenberger/rave
- GenFit interface: https://github.com/GenFit/GenFit/tree/main/GFRave

Usage in FWD Tracking:
```cpp
std::vector< genfit::GFRaveVertex * > findFwdVertices( const vector<GenfitTrackResult> &globalTracks ){
        // we will return a vector of vertices
        std::vector< genfit::GFRaveVertex * > raveVertices;

        
        // The RAVE factory needs the (bare) track pointers for vertex finding
        vector<genfit::Track*> tracks;
        for ( auto gtr : globalTracks ){
            if ( gtr.mTrack ){
                tracks.push_back( gtr.mTrack.get() );
            }
        }

        bool useBeamConstraint = false;
        if ( useBeamConstraint ){
            // TODO: load "official" beamline constraint parameters
            TMatrixDSym bscm(3);
            const double bssXY = 2.0;
            bscm(0, 0) = bssXY*bssXY;
            bscm(1, 1) = bssXY*bssXY;
            bscm(2, 2) = 50.5 * 50.5;
            mGFRVertices.setBeamspot( TVector3( 0, 0, 0 ), bscm );
        }



        mGFRVertices.findVertices( &raveVertices, tracks, useBeamConstraint );
        LOG_DEBUG << "raveVertices.size() = " << raveVertices.size() << endm;
        for ( auto vert : raveVertices ){
            LOG_DEBUG << TString::Format( "GFRaveVertex vertex @(%f, %f, %f)\n\n", vert->getPos().X(), vert->getPos().Y(), vert->getPos().Z() ) << endm;
            LOG_DEBUG << "GFRaveVertex\n";
            LOG_DEBUG << "Position: "; vert->getPos().Print();
            LOG_DEBUG << "Covariance: "; vert->getCov().Print();
            LOG_DEBUG << "Ndf: " << vert->getNdf() << ", Chi2: " << vert->getChi2() << ", Id: " << vert->getId() << "\n";
            LOG_DEBUG << "Number of tracks: " << vert->getNTracks() << "\n";
        }

        return raveVertices;
    }
```